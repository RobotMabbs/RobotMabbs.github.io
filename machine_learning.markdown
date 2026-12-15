---
layout: page
title: Machine Learning
permalink: /machine_learning/
---

Hi! For a final project in a machine learning course I thought it would be fun to create my own support vector machine algorithm (SVM) and train it to recognize numbers using 
the MNIST database, a set of 70,000 28 &times; 28 images showing handwritten digits collected in the 90s. This is a classic machine learning problem, so I thought it would be fun to recreate and learn from. On this website I have included a space where you can 
draw numbers 0-9 and you can see how the model I trained classifies the drawings.
<!--
Source - https://stackoverflow.com/a/8398189
Posted by user1083202, modified by community. See post 'Timeline' for change history
Retrieved 2026-12-13, License - CC BY-SA 3.0
Modified 2026-12-13
-->
<style>
  .sketch { display: flex; gap: 20px; align-items: flex-start; flex-wrap: wrap; }
  #can { background: black; border: 2px solid; touch-action: none; cursor: crosshair; max-width: 100%; }
  .controls { margin-top: 10px; }
  #result { font-size: 1.1em; margin-bottom: 8px; min-height: 1.5em; }
  #result strong { font-size: 2.2em; }
  #seen { width: 112px; height: 112px; image-rendering: pixelated; border: 1px solid; background: black; }
  .bar { display: flex; align-items: center; gap: 6px; font-family: monospace; font-size: 0.85em; }
  .bar span.fill { display: inline-block; height: 10px; background: currentColor; opacity: 0.6; }
</style>

<div class="sketch">
  <div>
    <canvas id="can" width="280" height="280">Your browser does not support the HTML canvas tag.</canvas>
    <div class="controls">
      <input type="button" value="clear" onclick="erase()">
    </div>
  </div>
  <div>
    <div id="result">Loading model...</div>
    <p style="margin-top:12px">What the model sees (28&times;28):</p>
    <canvas id="seen" width="28" height="28"></canvas>
  </div>
  <div id="bars"></div>
</div>

SVMs are supervised learning methods that classify data by choosing a divider (a hyperplane) between classes that maximizes the gap, or margin, between the classes. The points closest to the hyperplane are called support vectors, and they define the margin. For a simple 2D case this would look like the below image, where the hyperplane in 2D is just the dotted line, and the boundary between the two classes is maximized. 

<div style="text-align: center;"> <img src="{{ '/assets/images/machine_learning/example.png' | relative_url }}" alt="A simple linear SVM example" width="600"> </div>

A simple linear SVM is a binary classifier, yet the model created is able to detect all 10 digits we draw. To do this, I used a one vs one approach, which essentially creates a classifier for each pair of classes. In the case of classifying digits, 45 models are needed, one to classify 0 vs 1, 0 vs 2, 0 vs 3 all the way to 8 vs 9. When predicting the digit, each model is used and votes for the digit it believes that image is. The digit with the most votes wins (a tie being broken by summed margins, rather than just the binary classification). These votes are the bars on the right side of the image.

It might not be clear how the 28 &times; 28 image is neatly separated by a plane. We first have to consider how the data is stored. The image consists of 784 grayscale pixels, so we flatten this into an array of 784 elements (we also normalize the pixel values from 0-1).* Every image thus corresponds to a point in 784D space, which can be separated using a 783D plane. While a linear classifier does reasonably well, and can be accurate more than 90% of the time on the MNIST training/testing data, sometimes the data is not linearly separated, like the example below. 

<div> 
  <figure style="display: flex; flex-direction: column; align-items: center; margin: 1em auto;">
    <img src="{{ '/assets/images/machine_learning/kernel_svm.png' | relative_url }}" alt="How a kernel helps separate data" width="600"> 
    <figcaption><a href="https://www.geeksforgeeks.org/machine-learning/ml-non-linear-svm/">Geeks for Geeks</a></figcaption>
  </figure>
</div>
To get around this a kernel is applied to essentially transform the data into a higher dimensional space, where now the data is linearly seperable. For my models I used a radial basis function (RBF), which captures patterns based on how close together points are. Ideally, similar looking numbers will end near each other in space, and the model can correctly classify them. 

I create the SVM used in this project from scratch using Python and NumPy (without scikit-learn). Each of the 45 one vs one classifiers is trained with a kernelized version of the Pegasos algorithm, which is stochastic gradient descent on the hinge loss. Essentially, the model repeatedly picks a random training image, checks whether it is classified correctly with enough room to spare, and if not, adjusts the boundary to fix it.

I trained on 10,000 images from the MNIST training set, so each pair of digits is learned from roughly 2,000 images. I set aside 2,000 more images to tune the settings, and the ~97% accuracy above is measured on MNIST's separate 10,000-image test set, which the model never saw while I was tuning. The settings I tuned were:

- **Regularization (&lambda; = 0.0001):** how strongly the model is pushed toward a wide, simple margin instead of fitting every training image exactly.
- **RBF width (&gamma; = 1/784):** how quickly "similarity" between two images drops off as their pixels differ.
- **Training passes:** 10 passes over the data for each classifier.

The pixel values are standardized before training. I used a subset instead of all 60,000 images to keep training fast and more importantly the model file small for this website. The trained model is just the support vectors (the training images that define each boundary) and their weights, saved as a roughly 8 MB file. The prediction you see on this page runs in your browser with JavaScript, so nothing is sent to a server.
The model trained is by no means perfect, but does a reasonable job of predicting with an accuracy on the MNIST test data of about 97%. 

<div style="padding: 15px;"></div>

*The numbers drawn on this website are also preprocessed in a similar way to how the MNIST data was originally. The image is scaled to 20 &times; 20, then the center (center of mass) of the digit is placed in the middle of the 28 &times; 28 image. This is so that the numbers are consistently measured and the model can be used effectively. 

<script>
  var canvas, ctx, drawing = false, prevX = 0, prevY = 0;
  var strokeColor = "white", lineWidth = 20;
  var model = null;

  /* ---------- drawing ---------- */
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
      canvas.addEventListener(evt, function () {
        if (!drawing) return;
        drawing = false;
        classify();
      });
    });

    loadModel();
  }

  function erase() {
    fillBlack();
    document.getElementById("bars").innerHTML = "";
    document.getElementById("result").textContent = model ? "Draw a digit (0-9)" : "Loading model...";
    document.getElementById("seen").getContext("2d").clearRect(0, 0, 28, 28);
  }

  /* ---------- model loading ---------- */
  function loadModel() {
    fetch("{{ '/assets/svm_model.json' | relative_url }}")
      .then(function (r) { return r.json(); })
      .then(function (m) {
        var bin = atob(m.sv);
        var sv = new Float32Array(bin.length);
        for (var i = 0; i < bin.length; i++) sv[i] = bin.charCodeAt(i) / 255;
        m.svF = sv;
        // Training used standardized pixels: (p - mean) / std.
        // Distances in [0,1] pixel space equal std^2 times distances in
        // standardized space, so fold that into gamma and skip the mean.
        m.gammaEff = m.gamma / (m.std * m.std);
        model = m;
        document.getElementById("result").textContent = "Draw a digit (0-9)";
      })
      .catch(function () {
        document.getElementById("result").textContent = "Could not load the model.";
      });
  }

  /* ---------- preprocessing: make the drawing look like MNIST ---------- */
  // MNIST digits are cropped to their bounding box, scaled to fit 20x20
  // (keeping aspect ratio), then centered by center of mass in a 28x28 image.
  function preprocess() {
    var W = canvas.width, H = canvas.height;
    var d = ctx.getImageData(0, 0, W, H).data;
    var g = new Float32Array(W * H);
    var minX = W, minY = H, maxX = -1, maxY = -1;
    for (var y = 0; y < H; y++) {
      for (var x = 0; x < W; x++) {
        var v = d[(y * W + x) * 4] / 255;
        g[y * W + x] = v;
        if (v > 0.1) {
          if (x < minX) minX = x;
          if (x > maxX) maxX = x;
          if (y < minY) minY = y;
          if (y > maxY) maxY = y;
        }
      }
    }
    if (maxX < 0) return null;                       // nothing drawn

    var cw = maxX - minX + 1, ch = maxY - minY + 1;
    var s = 20 / Math.max(cw, ch);
    var tw = Math.max(1, Math.round(cw * s)), th = Math.max(1, Math.round(ch * s));

    // area-average resample of the cropped box to tw x th
    var small = new Float32Array(tw * th);
    for (var ty = 0; ty < th; ty++) {
      var y0 = minY + ty * ch / th, y1 = minY + (ty + 1) * ch / th;
      for (var tx = 0; tx < tw; tx++) {
        var x0 = minX + tx * cw / tw, x1 = minX + (tx + 1) * cw / tw;
        var sum = 0, cnt = 0;
        for (var yy = Math.floor(y0); yy < Math.ceil(y1); yy++) {
          for (var xx = Math.floor(x0); xx < Math.ceil(x1); xx++) {
            sum += g[yy * W + xx];
            cnt++;
          }
        }
        small[ty * tw + tx] = sum / cnt;
      }
    }

    // paste into the middle of a 28x28 image
    var img = new Float32Array(784);
    var ox = Math.floor((28 - tw) / 2), oy = Math.floor((28 - th) / 2);
    for (var r = 0; r < th; r++) {
      for (var c = 0; c < tw; c++) img[(r + oy) * 28 + (c + ox)] = small[r * tw + c];
    }

    // shift so the center of mass sits at the image center
    var m = 0, mx = 0, my = 0;
    for (var yi = 0; yi < 28; yi++) {
      for (var xi = 0; xi < 28; xi++) {
        var p = img[yi * 28 + xi];
        m += p; mx += p * xi; my += p * yi;
      }
    }
    var shiftX = Math.round(13.5 - mx / m), shiftY = Math.round(13.5 - my / m);
    var out = new Float32Array(784);
    for (var y2 = 0; y2 < 28; y2++) {
      for (var x2 = 0; x2 < 28; x2++) {
        var nx = x2 + shiftX, ny = y2 + shiftY;
        if (nx >= 0 && nx < 28 && ny >= 0 && ny < 28) out[ny * 28 + nx] = img[y2 * 28 + x2];
      }
    }
    return out;
  }

  function showSeen(px) {
    var c = document.getElementById("seen").getContext("2d");
    var id = c.createImageData(28, 28);
    for (var i = 0; i < 784; i++) {
      var v = Math.round(px[i] * 255);
      id.data[i * 4] = v; id.data[i * 4 + 1] = v; id.data[i * 4 + 2] = v; id.data[i * 4 + 3] = 255;
    }
    c.putImageData(id, 0, 0);
  }

  /* ---------- SVM prediction (one-vs-one, RBF kernel) ---------- */
  function predict(x) {
    var n = model.n_sv, sv = model.svF, g = model.gammaEff;
    var k = new Float32Array(n);
    for (var j = 0; j < n; j++) {
      var off = j * 784, s = 0;
      for (var p = 0; p < 784; p++) {
        var diff = x[p] - sv[off + p];
        s += diff * diff;
      }
      k[j] = Math.exp(-g * s);
    }
    var votes = new Array(10).fill(0), margin = new Array(10).fill(0);
    model.pairs.forEach(function (pr) {
      var dsum = 0;
      for (var t = 0; t < pr.idx.length; t++) dsum += pr.coef[t] * k[pr.idx[t]];
      if (dsum > 0) votes[pr.b]++; else votes[pr.a]++;
      var th = Math.tanh(dsum);
      margin[pr.b] += th;
      margin[pr.a] -= th;
    });
    var np = model.pairs.length, best = 0, score = [];
    for (var c = 0; c < 10; c++) {
      score[c] = votes[c] + margin[c] / (2 * np);   // margins only break ties
      if (score[c] > score[best]) best = c;
    }
    return { digit: best, votes: votes };
  }

  function classify() {
    if (!model) return;
    var px = preprocess();
    if (!px) return;
    showSeen(px);
    var res = predict(px);
    document.getElementById("result").innerHTML = "Prediction: <strong>" + res.digit + "</strong>";
    var html = "";
    for (var c = 0; c < 10; c++) {
      html += '<div class="bar"><span>' + c + '</span><span class="fill" style="width:' +
              (res.votes[c] * 5) + 'px"></span><span>' + res.votes[c] + '</span></div>';
    }
    document.getElementById("bars").innerHTML = html;
  }

  document.addEventListener("DOMContentLoaded", init);
</script>