# Valentine-<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Will You Be My Valentine?</title>
    <style>
        body { font-family: 'Arial', sans-serif; text-align: center; background-color: #ffe6e6; display: flex; flex-direction: column; align-items: center; justify-content: center; height: 100vh; margin: 0; overflow: hidden; }
        h1 { color: #d63384; margin-bottom: 20px; }
        .container { position: relative; width: 100%; max-width: 400px; }
        img { width: 250px; border-radius: 15px; margin-bottom: 20px; box-shadow: 0 4px 15px rgba(0,0,0,0.1); }
        .buttons { display: flex; gap: 20px; justify-content: center; position: relative; height: 50px; }
        button { padding: 12px 25px; font-size: 1.1rem; border: none; border-radius: 8px; cursor: pointer; transition: transform 0.2s; }
        #yesBtn { background-color: #28a745; color: white; }
        #noBtn { background-color: #dc3545; color: white; position: absolute; }
    </style>
</head>
<body>

    <h1 id="questionText">Will you be my Valentine? 🥺</h1>
    <img id="statusGif" src="https://media.giphy.com/media/v1.Y2lkPTc5MGI3NjExOHpwaG5ybmJ6bTV6bmV6bmV6bmV6bmV6bmV6bmV6bmV6bmV6JmVwPXYxX2ludGVybmFsX2dpZl9ieV9pZCZjdD1n/c76IJLufpN0oLWOKXy/giphy.gif" alt="Pleading Puppy">

    <div class="container">
        <div class="buttons">
            <button id="yesBtn" onclick="celebrate()">Yes!</button>
            <button id="noBtn" onmouseover="moveButton()" ontouchstart="moveButton()">No</button>
        </div>
    </div>

    <script>
        function moveButton() {
            const noBtn = document.getElementById('noBtn');
            const x = Math.random() * (window.innerWidth - noBtn.offsetWidth);
            const y = Math.random() * (window.innerHeight - noBtn.offsetHeight);
            noBtn.style.left = x + 'px';
            noBtn.style.top = y + 'px';
        }

        function celebrate() {
            document.getElementById('questionText').innerText = "YAY! Best Valentine Ever! ❤️";
            document.getElementById('statusGif').src = "https://media.giphy.com/media/v1.Y2lkPTc5MGI3NjExOHpwaG5ybmJ6bTV6bmV6bmV6bmV6bmV6bmV6bmV6bmV6bmV6JmVwPXYxX2ludGVybmFsX2dpZl9ieV9pZCZjdD1n/l41lI4bYaloS97y4o/giphy.gif"; // Celebratory GIF
            document.getElementById('noBtn').style.display = 'none';
        }
    </script>
</body>
</html>
