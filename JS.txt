let pdfDoc = null;
let pageNum = 1;
let canvas = document.getElementById("pdfCanvas");
let ctx = canvas.getContext("2d");
let mode = "text";
let drawing = false;

pdfjsLib.GlobalWorkerOptions.workerSrc =
  "https://cdnjs.cloudflare.com/ajax/libs/pdf.js/2.16.105/pdf.worker.min.js";

document.getElementById("pdfUpload").addEventListener("change", e => {
  let file = e.target.files[0];
  let reader = new FileReader();
  reader.onload = function () {
    pdfjsLib.getDocument(new Uint8Array(this.result)).promise.then(pdf => {
      pdfDoc = pdf;
      renderPage(pageNum);
    });
  };
  reader.readAsArrayBuffer(file);
});

function renderPage(num) {
  pdfDoc.getPage(num).then(page => {
    let viewport = page.getViewport({ scale: 1.5 });
    canvas.width = viewport.width;
    canvas.height = viewport.height;

    page.render({ canvasContext: ctx, viewport });
  });
}

function prevPage() {
  if (pageNum > 1) {
    pageNum--;
    renderPage(pageNum);
  }
}

function nextPage() {
  if (pageNum < pdfDoc.numPages) {
    pageNum++;
    renderPage(pageNum);
  }
}

function enableText() { mode = "text"; }
function enableDraw() { mode = "draw"; }

canvas.addEventListener("mousedown", e => {
  if (mode === "draw") {
    drawing = true;
    ctx.beginPath();
    ctx.moveTo(e.offsetX, e.offsetY);
  } else {
    addText(e.offsetX, e.offsetY);
  }
});

canvas.addEventListener("mousemove", e => {
  if (drawing && mode === "draw") {
    ctx.lineTo(e.offsetX, e.offsetY);
    ctx.stroke();
  }
});

canvas.addEventListener("mouseup", () => drawing = false);

function addText(x, y) {
  let text = document.getElementById("textInput").value;
  if (!text) return;

  ctx.fillStyle = document.getElementById("textColor").value;
  ctx.font = document.getElementById("fontSize").value + "px Arial";
  ctx.fillText(text, x, y);
}

function clearCanvas() {
  renderPage(pageNum);
}

function downloadPDF() {
  let link = document.createElement("a");
  link.download = "EDIT_PDF.png";
  link.href = canvas.toDataURL();
  link.click();
}
