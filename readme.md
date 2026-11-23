# 處理街景照片流程

## 根據照片的 EXIF 時間寫入 GPX 軌跡座標並上傳

1. 用 insta360 Studio 輸出 360 照片
2. 用 exiftool 根據 gpx 寫入 GPS coord 上去照片

    時間必須要是 GMT，如果用+8 mapillary 會錯
    ```
    geotag_with_gpx origin test.gpx geocoded
    geotag_with_gpx origin test.gpx geocoded +09:00 //如果照片不在本地時區拍攝，就要加上時區參數
    ```
3. 根據 GPS 座標去除重複照片
    ```
    checkimg-latlong-dup geocoded dupe
    ```
4. 移除低於 1kph 以下的圖片移除（行車）
    ```
    checkimg-speed-dupe geocoded dupe 1 --until-stable
    ```
5. 手動檢視並刪除重複的照片
6. 計算並寫入方位角 interpolate
    ```
    calcimg-dir geocoded 180
    ```
7. 上傳 mapillary
    ```
    mapillary_tools process_and_upload geocoded \
        --user_name "irvinfly" \
        --organization_key "314354923595106"
    ```
8. 上傳 Panoramax
    ```
    panoramax_cli upload --api-url https://panoramax.osm.tw --split-distance 200 geocoded
    ```

9. 從 geocoded JPG 產生含 `<time>` 與分段 `<trkseg>` 的 GPX 軌跡。
    ```
    jpg-to-gpx geocoded output-segmented.gpx --force
    ```

    批次處理指定 root 第一層的每個資料夾，在各資料夾內產生同名 GPX：
    ```
    jpg-to-gpx --batch photos --force
    ```

    每份 GPX 會遞迴讀取該資料夾下所有 JPG，並依照片所在資料夾建立具名
    `<trk>`；同一個 `<trk>` 內仍會依距離、時間差或缺少 GPS 拆成多個
    `<trkseg>`。

## 將 MIO 行車記錄器影片轉成街景照片並上傳 Panoramax

1. 首次進行時依 [MIO 工具 README](mio-dashcam-mp4-to-jpg/README.md) 安裝相關依賴套件。
2. 使用 `mio-dashcam-mp4-to-jpg`，批次從影片擷取 JPEG 並寫入 GPS 等 EXIF 標籤。`--offset` 為拍攝地當時的 UTC 時差（例如日本為 `+09:00`）。可先加 `--dry-run` 確認配對；下方的幀位移與裁切值是 MiVu 868W 的範例，請依實際畫面調整。

   ```bash
   cd mio-dashcam-mp4-to-jpg
   node batch-extract.js \
     --video ./MIO/F \
     --nmea ./MIO/NMEA \
     --out ./MIO_out \
     --offset +08:00 \
     --jpeg-quality 3 \
     --frame-offset 7 \
     --crop 2560x1355 \
     --make Mio \
     --model "MiVu 868W"
   ```

3. 檢查照片定位與車速，篩掉不適合上傳的照片。
   - 可將轉出的 JPEG 匯入 [HoudahGeo](https://www.houdah.com/houdahGeo)（Mac），在地圖上確認照片定位，移除明顯偏移的遇到照片。
   - 移除時速低於 **4 km/h** 的照片，例如篩除停等紅燈或緩慢時拍到的重複畫面。

4. 上傳篩選後的照片到 Mapillary 與 Panoramax。

## 下載 Mapillary 圖片

1. 截取特定使用者的 sequences 清單
    ```
    source mapillary_env/bin/activate && python3 find_sequences_of_user.py irvinfly -f regular
    ```
2. 批次下載該清單下的照片
    ```
    source mapillary_env/bin/activate && python3 batch_downloader.py sequences_irvinfly.txt
    ```
