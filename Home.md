<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <title>画像から緯度経度を取得して地図表示</title>
    <script src="https://cdn.jsdelivr.net/npm/exif-js"></script>
    <style>
        body { font-family: sans-serif; padding: 20px; }
        #output { margin-top: 20px; margin-bottom: 20px; font-weight: bold; font-size: 1.2em; color: #333; }
        .error { color: red; }
        #map-container { margin-top: 20px; }
        /* 地図の見た目を少し整えるスタイル */
        iframe { border: none; box-shadow: 0 2px 5px rgba(0,0,0,0.2); border-radius: 8px; }
    </style>
</head>
<body>

    <h2>JPG画像から緯度経度を抽出＆Googleマップ表示</h2>
    <p>ローカルの画像ファイルを選択してください。</p>
    
    <input type="file" id="imageInput" accept="image/jpeg, image/jpg">
    
    <div id="output"></div>

    <div id="map-container"></div>

    <script>
        document.getElementById('imageInput').addEventListener('change', function(e) {
            const file = e.target.files[0];
            const outputDiv = document.getElementById('output');
            const mapContainer = document.getElementById('map-container');
            
            // 別の画像が選ばれたときに前回の結果をリセットする
            outputDiv.textContent = "";
            outputDiv.className = "";
            mapContainer.innerHTML = "";

            if (!file) return;

            // EXIFデータを読み込む
            EXIF.getData(file, function() {
                const lat = EXIF.getTag(this, "GPSLatitude");
                const latRef = EXIF.getTag(this, "GPSLatitudeRef");
                const lng = EXIF.getTag(this, "GPSLongitude");
                const lngRef = EXIF.getTag(this, "GPSLongitudeRef");

                if (lat && lng && latRef && lngRef) {
                    // 度・分・秒(DMS)を10進数(DD)に変換
                    const latitude = convertDMSToDD(lat[0].valueOf(), lat[1].valueOf(), lat[2].valueOf(), latRef);
                    const longitude = convertDMSToDD(lng[0].valueOf(), lng[1].valueOf(), lng[2].valueOf(), lngRef);

                    // 1. 指定された形式でテキスト出力
                    outputDiv.innerText = `location: "${latitude}, ${longitude}"`;

                    // 2. Googleマップの埋め込み (iframeを使用)
                    // URLのパラメータ「z=16」は地図のズームレベル（数値が大きいほど拡大）です
                    const mapUrl = `https://maps.google.com/maps?q=${latitude},${longitude}&hl=ja&z=16&output=embed`;
                    
                    // iframeタグを生成して地図表示エリアに挿入
                    mapContainer.innerHTML = `<iframe width="600" height="450" src="${mapUrl}" allowfullscreen loading="lazy"></iframe>`;

                } else {
                    outputDiv.className = "error";
                    outputDiv.innerText = "エラー: 選択した画像にはGPS情報（緯度経度）が含まれていません。";
                }
            });
        });

        // DMS（度・分・秒）からDD（10進数）への変換関数
        function convertDMSToDD(degrees, minutes, seconds, direction) {
            let dd = degrees + (minutes / 60) + (seconds / 3600);
            if (direction === "S" || direction === "W") {
                dd = dd * -1;
            }
            return dd;
        }
    </script>

</body>
</html>