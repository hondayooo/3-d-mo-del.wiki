Welcome to the 3-d-mo-del wiki!

gitcommit
https://qiita.com/mt-blue-sou/items/e28ae0b27a7911c302d5


htmlcapture
https://qiita.com/RIKIgigasu/items/0c710fa608dd5a7a45cb

https://dotnsf.blog.jp/archives/1079153359.html

//<!DOCTYPE html>
//<html lang="ja">
//<head>
  <meta charset="UTF-8">
  <title>カメラ画像表示</title>
//</head>
//<body>
  <h2>カメラで写真を撮って表示</h2>
  
  <input type="file" id="cameraInput" accept="image/*" capture="environment">
  <br><br>
  <img id="preview" src="" alt="撮影した画像がここに表示されます" style="max-width: 100%; height: auto; display: none;">

  <script>
    const cameraInput = document.getElementById('cameraInput');
    const preview = document.getElementById('preview');

    cameraInput.addEventListener('change', function(event) {
      const file = event.target.files[0];
      if (file) {
        const reader = new FileReader();
        reader.onload = function(e) {
          preview.src = e.target.result;
          preview.style.display = 'block';
        };
        reader.readAsDataURL(file);
      }
    });
//  </script>
//</body>
//</html>


////////////
// Barcode Detection API が利用可能かを確認
//if ('BarcodeDetector' in window) {
  // BarcodeDetectorのインスタンスを作成
  const barcodeDetector = new BarcodeDetector();

  // 読み取りたい画像要素、またはビデオ要素を準備
  const imageElement = document.querySelector('img'); 

  // 検出を実行
  barcodeDetector.detect(imageElement)
    .then(barcodes => {
      barcodes.forEach(barcode => {
        // QRコードが検出された場合の処理
        if (barcode.format === 'qr_code') {
          console.log('QRコードのデータ:', barcode.rawValue);
        }
      });
    })
    .catch(err => {
      console.error('QRコードの検出に失敗しました', err);
    });
} else {
  console.log('このブラウザは Barcode Detection API をサポートしていません。');
}


https://qiita.com/thetensnkrs24/items/117741d20188d750d89c

https://kuroeveryday.blogspot.com/2017/12/barcode-scaner-with-quaggajs.html

https://qiita.com/tinymouse/items/6aa75c30f828fe3f0c42

https://ar-note.com/%E3%80%90javascript%E3%80%91html5-qrcode%E3%81%A7%E3%83%90%E3%83%BC%E3%82%B3%E3%83%BC%E3%83%89%E3%83%BBqr%E3%82%B3%E3%83%BC%E3%83%89%E3%83%AA%E3%83%BC%E3%83%80%E3%83%BC%E3%82%92%E7%B0%A1%E5%8D%98/


画像生成[stable-diffusion-webui](https://github.com/AUTOMATIC1111/stable-diffusion-webui)
git　　　https://git-scm.com/install/windows


画像生成[ComfyUI](https://github.com/comfyanonymous/ComfyUI)

画像生成[stable-diffusion-webui-forge](https://github.com/lllyasviel/stable-diffusion-webui-forge)

画像生成　https://krita.org/ja/
　　　　　プラグイン[krita-ai-diffusion](https://github.com/Acly/krita-ai-diffusion)　　https://github.com/Acly/krita-ai-diffusion/releases
　　　　　プラグイン[krita-vision-tools](https://github.com/Acly/krita-vision-tools)　　https://github.com/Acly/krita-vision-tools/releases

音声生成[bark](https://github.com/suno-ai/bark)

音楽生成[audiocraft](https://github.com/facebookresearch/audiocraft)

2d、3d編集ソフト　https://www.blender.org/download/lts/4-5/#versions