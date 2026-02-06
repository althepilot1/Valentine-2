# Valentine-2
<!DOCTYPE html>
<html>
<head>
  <title>Be My Valentine?</title>
  <style>
    body {
      text-align: center;
      font-family: Arial, sans-serif;
      margin-top: 100px;
      background-color: #ffe6f0;
    }
    button {
      font-size: 20px;
      padding: 10px 20px;
      margin: 10px;
    }
    #no {
      position: absolute;
    }
  </style>
</head>
<body>

<h1>Will you be my Valentine? 💘</h1>

<button onclick="alert('YAY 💖 I knew you’d say yes 😍')">Yes</button>
<button id="no" onmouseover="moveNo()">No</button>

<script>
  function moveNo() {
    const x = Math.random() * (window.innerWidth - 100);
    const y = Math.random() * (window.innerHeight - 50);
    document.getElementById('no').style.left = x + 'px';
    document.getElementById('no').style.top = y + 'px';
  }
</script>

</body>
</html>
