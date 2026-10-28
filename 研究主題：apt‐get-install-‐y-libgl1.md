# 主題

```
apt-get install -y libgl1
```

# libgl1 是必要的嗎？什麼時候會用到？

`libgl1` 不是 MinerU 模型推論本身必需的套件；是否需要，主要取決於你安裝的 OpenCV 等原生函式庫。最常見的情況是：一般版 `opencv-python` 在執行 **`import cv2`** 時就需要 `libGL.so.1`，即使你完全沒有開視窗，也可能因為缺少它而失敗。[1]

對你目前沿用的官方 Dockerfile，我建議先保留；若要精簡 image，再透過下面的檢查確認能否移除。

## 1. `libgl1` 是什麼？什麼時候會用到？

在 Debian／Ubuntu 類型的 image 中，`libgl1` 提供 `libGL.so.1`，屬於 OpenGL 的執行期共享函式庫與分派層；它不是 CUDA、不是 NVIDIA 驅動，也不是模型權重。[2][3]

在 MinerU 這類文件處理環境，常見的依賴鏈是：

```text
文件解析程式或其依賴
    ↓
import cv2
    ↓
載入 OpenCV 的原生共享函式庫
    ↓
若這個 OpenCV build 連結了 libGL.so.1
    ↓
系統必須找得到 libGL.so.1
```

因此，不一定要執行到 `cv2.imshow()` 才需要它。一般版 OpenCV 可能在 import 階段就載入圖形相關相依套件，缺少時會出現：[1]

```text
ImportError: libGL.so.1: cannot open shared object file:
No such file or directory
```

換句話說，這往往是「OpenCV 如何編譯與打包」帶來的需求，不代表 OCR、圖片縮放或表格辨識本身需要 OpenGL。[1]

## 2. 哪些情況可以不安裝？

| 環境 | 是否需要額外安裝 `libgl1`？ |
|---|---|
| 一般版 `opencv-python`，且載入時需要 `libGL.so.1`，image 裡又沒有 | 需要，否則可能連 `import cv2` 都失敗。[1] |
| 使用 `opencv-python-headless`，且沒有其他套件依賴 OpenGL | 通常不需要；headless 版本刻意避開 Qt／OpenGL 等 GUI 相依。[1] |
| Base image 已經提供 `libGL.so.1` | 不需要重複安裝，但仍應驗證最終環境。 |
| 只是下載模型，沒有載入相關影像處理套件 | 下載動作本身不需要 OpenGL；但 CLI 若提前 import 相關套件，仍可能觸發相依問題。 |

所以，不能單憑「我只提供 API、沒有 GUI」就判斷可以刪除；要看實際安裝進 image 的套件。

## 3. 如何確認你的 image 能不能拿掉它？

### 先在最終套件安裝完成後測試 OpenCV

在 Dockerfile 的 `pip install` 後加：

```dockerfile
RUN python3 -c \
    "import cv2; print('OpenCV:', cv2.__version__); print('Path:', cv2.__file__)"
```

這可以在 build 階段提早抓到 `libGL.so.1` 等載入錯誤，而不是等 API 接到文件後才發現。[1]

要測試是否真的能移除，應先註解 `apt-get install ... libgl1`，再重新 build。若 base image 原本就有這個 library，這個測試只代表「不必再額外安裝」，不代表所有套件都不依賴它。

### 檢查 OpenCV 原生函式庫的動態相依

在建好的 image 中執行：

```bash
docker run --rm --entrypoint /bin/bash mineru:4 -lc '
python3 -m pip list | grep -i opencv || true

find /usr/local/lib /usr/lib /opt \
  -type f -path "*/cv2/*.so" \
  -exec sh -c '"'"'
    for so do
      echo "=== $so ==="
      ldd "$so" | grep -E "libGL|libGLX|libEGL|not found" || true
    done
  '"'"' sh {} + 2>/dev/null
'
```

判讀重點：

```text
libGL.so.1 => not found
```

代表該 OpenCV build 需要它，但環境缺少。

```text
libGL.so.1 => /lib/x86_64-linux-gnu/libGL.so.1 (...)
```

代表確實依賴它，只是已經由 image 中的某個套件提供。OpenCV 官方 issue 有同類型的載入問題與 headless 替代說明。[1]

最後仍要實際測一份掃描 PDF／圖片的 `--tier basic` 解析；`import cv2` 成功只是第一層檢查，不等於整個 pipeline 都正常。

## 4. 你的 Dockerfile 應該怎麼選？

### 優先穩定：保留官方做法

```dockerfile
RUN apt-get update \
    && apt-get install -y --no-install-recommends libgl1 \
    && rm -rf /var/lib/apt/lists/*
```

這是補足一般版 OpenCV 可能需要的系統 runtime，不代表容器會啟動桌面環境。[1][2]

### 優先精簡：評估改用 headless OpenCV

`opencv-python-headless` 更適合不開視窗的服務，但不要只額外安裝它、同時留下原本的 `opencv-python`：它們共用 `cv2` 命名空間，而且其他套件若明確依賴一般版，後續 `pip install` 仍可能把它裝回來。[1]

因此，以你現在要先跑通 MinerU pipeline 的階段，先保留 `libgl1` 比較省事；等 API 與真實文件解析都正常，再固定依賴版本、切換 headless 並驗證是否能移除。

來源
[1] Latest version (4.3.0.38) fails on import - libGL.so.1: cannot... https://github.com/opencv/opencv-python/issues/370
[2] Debian -- Details of package libgl1 in sid https://packages.debian.org/sid/libgl1
[3] Debian -- Package Contents Search Results -- libGL.so.1 https://packages.debian.org/search?suite=sid&arch=any&mode=path&searchon=contents&keywords=libGL.so.1
[4] Consider using opencv-python-headless instead? #3816 https://github.com/opendatalab/MinerU/discussions/3816
[5] libGL.so.1: cannot open shared object file: No such file or directory https://stackoverflow.com/questions/55313610/importerror-libgl-so-1-cannot-open-shared-object-file-no-such-file-or-directo
[6] 依赖版本冲突 · Issue #2942 · opendatalab/MinerU https://github.com/opendatalab/MinerU/issues/2942
[7] 昇腾910B踩坑MinerU 2.1.9记录（pipeline调通，vlm未知） https://github.com/opendatalab/MinerU/discussions/3233
[8] Docker启动报错：ImportError: libQt5Core-195a14c9.so.5.15 ... https://github.com/opendatalab/MinerU/issues/4534
[9] ModuleNotFoundError: No module named 'paddle' #1434 https://github.com/opendatalab/MinerU/issues/1434
[10] 启动web api服务和Gradio WebUI服务报错#4485 https://github.com/opendatalab/MinerU/discussions/4485
[11] Fix ImportError: libGL.so.1 Cannot Open Shared Object File https://www.codestudy.net/blog/importerror-libgl-so-1-cannot-open-shared-object-file-no-such-file-or-directory/
[12] Bug on running the UNIPipe on 0.10.5 · Issue #1180 https://github.com/opendatalab/MinerU/issues/1180
[13] libgl1_1.6.0-1_amd64.deb - Debian Repositories - pkgs.org https://debian.pkgs.org/12/debian-main-amd64/libgl1_1.6.0-1_amd64.deb.html
[14] 在docker内部执行python版opencv的cv2.imshow报错 提示 importerror l... https://un.csdn.net/3forr7qrwf
[15] 【解决方法】libGL.so.1: cannot open shared object file: No such f... https://blog.csdn.net/qq_50195602/article/details/124188467
