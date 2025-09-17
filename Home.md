Welcome to the 3-d-mo-del wiki!

gitcommit
https://qiita.com/mt-blue-sou/items/e28ae0b27a7911c302d5


htmlcapture
https://qiita.com/RIKIgigasu/items/0c710fa608dd5a7a45cb

https://dotnsf.blog.jp/archives/1079153359.html

<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <title>カメラ画像表示</title>
</head>
<body>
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
  </script>
</body>
</html>