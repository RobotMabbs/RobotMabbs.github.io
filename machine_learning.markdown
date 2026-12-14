---
layout: page
title: Machine Learning
permalink: /machine_learning/
---

Hi! For a final project in a machine learning course I thought it would be fun to create my own support vector machine algoritm (SVM) and train it to recognize numbers using 
the MNIST database. This is a classic machine learning problem, so I thought it would be fun to recreate and learn from. On this website I have included a space where you can 
draw numbers 0-9 and you can see how the model I trained classifies the drawings.
<!--
Source - https://stackoverflow.com/a/8398189
Posted by user1083202, modified by community. See post 'Timeline' for change history
Retrieved 2026-12-13, License - CC BY-SA 3.0
Modified 2026-12-13
-->
<style>
  .sketch { display: flex; gap: 20px; align-items: flex-start; flex-wrap: wrap; }
  #can { background: black; border: 2px solid; touch-action: none; cursor: crosshair; }
  #canvasimg { display: none; border: 2px solid; }
  .controls { margin-top: 10px; }
</style>

<div class="sketch">
  <div>
    <canvas id="can" width="280" height="280">Your browser does not support the HTML canvas tag.</canvas>
    <div class="controls">
      <input type="button" value="save" onclick="save()">
      <input type="button" value="clear" onclick="erase()">
    </div>
  </div>
  <img id="canvasimg" alt="Saved drawing">
</div>

<script>
  var canvas, ctx, drawing = false, prevX = 0, prevY = 0;
  var strokeColor = "white", lineWidth = 20;

  function getPos(e) {
    var rect = canvas.getBoundingClientRect();
    return {
      x: (e.clientX - rect.left) * (canvas.width / rect.width),
      y: (e.clientY - rect.top) * (canvas.height / rect.height)
    };
  }

  function fillBlack() {
    ctx.fillStyle = "black";
    ctx.fillRect(0, 0, canvas.width, canvas.height);
  }

  function init() {
    canvas = document.getElementById("can");
    ctx = canvas.getContext("2d");
    ctx.lineCap = "round";
    fillBlack();

    canvas.addEventListener("pointerdown", function (e) {
      drawing = true;
      var p = getPos(e);
      prevX = p.x; prevY = p.y;
      ctx.beginPath();
      ctx.fillStyle = strokeColor;
      ctx.arc(p.x, p.y, lineWidth / 2, 0, Math.PI * 2);
      ctx.fill();
      canvas.setPointerCapture(e.pointerId);
    });

    canvas.addEventListener("pointermove", function (e) {
      if (!drawing) return;
      var p = getPos(e);
      ctx.beginPath();
      ctx.moveTo(prevX, prevY);
      ctx.lineTo(p.x, p.y);
      ctx.strokeStyle = strokeColor;
      ctx.lineWidth = lineWidth;
      ctx.stroke();
      prevX = p.x; prevY = p.y;
    });

    ["pointerup", "pointercancel"].forEach(function (evt) {
      canvas.addEventListener(evt, function () { drawing = false; });
    });
  }
  function getMnistPixels() {
    var small = document.createElement("canvas");
    small.width = 28;
    small.height = 28;
    var sctx = small.getContext("2d");
    sctx.imageSmoothingEnabled = true;
    sctx.drawImage(canvas, 0, 0, 28, 28);   // downscale 280 -> 28

    var data = sctx.getImageData(0, 0, 28, 28).data;
    var pixels = new Array(784);
    for (var i = 0; i < 784; i++) {
      pixels[i] = data[i * 4];              // R channel (grayscale), 0-255
    }
    return pixels;                          // divide by 255 if you trained on 0-1
  }

  function erase() {
    ctx.clearRect(0, 0, canvas.width, canvas.height);
    document.getElementById("canvasimg").style.display = "none";
  }

  function save() {
    var img = document.getElementById("canvasimg");
    img.src = canvas.toDataURL();
    img.style.display = "inline";
    getMnistPixels();
  }

  document.addEventListener("DOMContentLoaded", init);
</script>

