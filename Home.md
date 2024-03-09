Welcome to the Hamin0924 wiki!
echo "# Hamin0924" >> README.md 
git init 
git add README.md 
git commit -m "첫 번째 커밋" 
git Branch -M 메인 
git 원격 추가 원본 https://github.com/chohamin/Hamin0924.git
 git push - 당신 원산지 메인
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <link rel="stylesheet" href="styles.css">
  <title>봄 버킷리스트</title>
</head>
<body>
  <div class="bucket-list">
    <div class="bucket-item" onclick="markDone(this)">버킷리스트 1</div>
    <div class="bucket-item" onclick="markDone(this)">버킷리스트 2</div>
    <div class="bucket-item" onclick="markDone(this)">버킷리스트 3</div>
    <!-- 나머지 버킷리스트 항목들 -->
  </div>

  <script>
    function markDone(element) {
      element.classList.toggle('done');
      if (element.classList.contains('done')) {
        alert('달성을 축하합니다!');
      }
    }
  </script>
</body>
</html>
body {
  margin: 0;
  font-family: Arial, sans-serif;
}

.bucket-list {
  display: grid;
  grid-template-columns: repeat(3, 160px);
  grid-template-rows: repeat(3, 160px);
  gap: 10px;
  padding: 20px;
  background: url('design_lv1.gif') center/cover;
}

.bucket-item {
  display: flex;
  align-items: center;
  justify-content: center;
  background-color: rgba(255, 255, 255, 0.8);
  border-radius: 10px;
  cursor: pointer;
  transition: background-color 0.3s ease;
}

.bucket-item:hover {
  background-color: rgba(255, 255, 255, 0.9);
}

.bucket-item.done {
  background-color: #aaffaa; /* 배경색을 변경하여 DONE 표시 */
}

