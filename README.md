<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img alt="Pranay Agarwal, AI/ML Engineer at MaxBrain Technologies" src="assets/header-light.svg" width="100%">
</picture>

<p align="center">
  <a href="https://pranay-agarwal.vercel.app"><b>Portfolio</b></a> &nbsp;·&nbsp;
  <a href="https://pranay-agarwal.vercel.app/resume">Résumé</a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/pranay-agarwal-83b177295/">LinkedIn</a> &nbsp;·&nbsp;
  <a href="https://scholar.google.com/citations?hl=en&user=L2xx3fgAAAAJ">Google Scholar</a> &nbsp;·&nbsp;
  <a href="https://orcid.org/0009-0009-6879-4074">ORCID</a> &nbsp;·&nbsp;
  <a href="mailto:pranayagarwal2511@gmail.com">Email</a>
</p>

<br>

I turn research into products people can use. At MaxBrain Technologies I went from collecting leaf photos on farms near Jaipur to published datasets, Springer papers, an app on Google Play and a device design registered with the Government of India. On my own, I build models that run entirely on the device: in a phone's browser or on a microcontroller.

## Shipped

<table>
  <tr>
    <td width="46%" valign="top"><a href="https://leafcheckup.vercel.app"><img src="assets/leafcheckup.jpg" alt="LeafCheckup" width="100%"></a></td>
    <td valign="top">
      <h3>LeafCheckup</h3>
      <p>Crop disease diagnosis from one leaf photo, running entirely in the phone's browser.</p>
      <ul>
        <li><b>94.9%</b> accuracy on 217 unseen leaves, leak-free split</li>
        <li><b>~120 ms</b> per photo with ONNX Runtime Web + WebAssembly</li>
        <li><b>0.993 AUROC</b> at refusing photos that aren't a supported leaf</li>
      </ul>
      <p><i>PyTorch · EfficientNet-B0 · ONNX Runtime Web · Next.js · FastAPI · PostgreSQL</i></p>
      <p><a href="https://leafcheckup.vercel.app"><b>Live</b></a> · <a href="https://github.com/agarwalpranay02/leafcheckup">Code</a> · <a href="https://pranay-agarwal.vercel.app/work#leafcheckup">Case study</a></p>
    </td>
  </tr>
  <tr>
    <td width="46%" valign="top"><a href="https://augleak.vercel.app"><img src="assets/augleak.jpg" alt="AugLeak" width="100%"></a></td>
    <td valign="top">
      <h3>AugLeak</h3>
      <p>Flags possible copies across train and test sets using pixels and class labels on your device. Installs as an app on phones and computers.</p>
      <ul>
        <li><b>98.85% → 87.03%</b> internal vs held-out CIFAR accuracy for a fully fine-tuned vision transformer (three seeds)</li>
        <li><a href="https://augleak.vercel.app/paper/results#transfer"><b>320 training runs across seven datasets</b></a>, including 40 full fine-tunes of DINOv2 ViT-S/14. In a separate ten-classifier comparison, validation copies cost 4.63 test accuracy points on Fashion-MNIST and 5.56 on MNIST.</li>
        <li><b>97.9% → 39.2%</b> internal vs screened holdout accuracy on PlantDoc-Aug (seven public datasets audited)</li>
        <li><a href="https://augleak.vercel.app/paper/results#selection"><b>29.2 points</b> lost on separate CIFAR test photos</a> when every validation photo had a training copy. Pixel filtering reduced the loss to 17.47 points and SSCD filtering to zero.</li>
        <li><b>0.732 / 0.683 / 0.598</b> copy-detection AP for pixel views, SSCD and DINOv2 on 12,750 brinjal variants</li>
      </ul>
      <p><i>Python · PyTorch · OpenCLIP · SciPy · TypeScript · Web Workers · Next.js · PWA</i></p>
      <p><a href="https://augleak.vercel.app"><b>Live</b></a> · <a href="https://github.com/agarwalpranay02/augleak">Code</a> · <a href="https://pranay-agarwal.vercel.app/work#augleak">Case study</a></p>
    </td>
  </tr>
  <tr>
    <td width="46%" valign="top"><a href="https://tinymotion.vercel.app"><img src="assets/tinymotion.jpg" alt="TinyMotion" width="100%"></a></td>
    <td valign="top">
      <h3>TinyMotion</h3>
      <p>Human activity recognition from phone motion sensors, small enough for a microcontroller.</p>
      <ul>
        <li><b>93.4 ± 1.1%</b> on 9 unseen people (UCI HAR, 5 seeds)</li>
        <li><b>92.8%</b> with the phone held at any angle</li>
        <li><b>85.7 KB</b> INT8 model, also exported as a dependency-free C99 header</li>
      </ul>
      <p><i>TensorFlow · TFLite Micro · C99 · TypeScript · Next.js</i></p>
      <p><a href="https://tinymotion.vercel.app"><b>Live</b></a> · <a href="https://github.com/agarwalpranay02/tinymotion">Code</a> · <a href="https://pranay-agarwal.vercel.app/work#tinymotion">Case study</a></p>
    </td>
  </tr>
  <tr>
    <td width="46%" valign="top"><a href="https://formfino.vercel.app"><img src="assets/formfino.jpg" alt="FormFino" width="100%"></a></td>
    <td valign="top">
      <h3>FormFino</h3>
      <p>Photos, signatures and PDFs sized to a form's exact upload rules, read from a screenshot. Nothing is uploaded.</p>
      <ul>
        <li><b>2.1 MB → 46 KB</b> photo at exactly 200 × 230 px</li>
        <li><b>11.6 MB → 484 KB</b> scanned PDF under a 500 KB cap</li>
        <li><b>69</b> file tools and <b>145</b> automated checks</li>
      </ul>
      <p><i>Next.js · TypeScript · pdf-lib · PDF.js · Tesseract.js</i></p>
      <p><a href="https://formfino.vercel.app"><b>Live</b></a> · <a href="https://github.com/agarwalpranay02/formfino">Code</a> · <a href="https://pranay-agarwal.vercel.app/work#formfino">Case study</a></p>
    </td>
  </tr>
</table>

## Research

- **A Hybrid Deep Learning Approach for Automated Plant Disease Diagnosis in Indian Ridge Gourd: Dataset Creation and Real-World Application**<br>
  **P. Agarwal**, P. Sharma, V. Sharma · MIND 2025, Springer CCIS · First author · [Paper](https://link.springer.com/chapter/10.1007/978-3-032-31233-4_7) · [Code](https://github.com/agarwalpranay02/Hybrid-Deep-Learning-for-Plant-Disease-Diagnosis)
- **A comprehensive review and bibliometric analysis of deep learning applications in plant disease detection**<br>
  P. Sharma, **P. Agarwal**, A. K. Bairwa, V. Sharma · Discover Artificial Intelligence, Springer Nature, 2026 · [Paper](https://doi.org/10.1007/s44163-026-02310-z)
- **TinyML-Based Lightweight Deep Learning Model for Human Activity Recognition on Edge Devices**<br>
  P. Sharma, **P. Agarwal**, J. Goyal · WCAIAA 2026, Springer LNNS · To appear

**Registered design** · No. 476293-001, The Patent Office, Government of India: an IoT device for real-time collection and augmentation of plant samples.<br>
**Open datasets** · [Ridge gourd leaves, 9,000 images](https://ieee-dataport.org/documents/preprocessed-indian-ridge-gourd-leaf-image-dataset-healthy-and-diseased-leaf-minor) (IEEE DataPort) · [Brinjal leaves, 13,600 images](https://data.mendeley.com/datasets/c39p3k87g2) (Mendeley Data)

## Experience

**AI/ML Engineer, MaxBrain Technologies** · Jan 2026 – present (Research Intern from Jul 2025)<br>
Bibliometric review of 1,081 papers, two public field datasets, a DenseNet121 + XGBoost model at 92.0%, and [Fasal Saathi](https://play.google.com/store/apps/details?id=com.param.finddiseaseai), an Android app on Google Play.

**Software Engineering Intern, Starlight Data Solutions** · May – Jul 2025<br>
An automated firmware tracking system: Python scrapers, a Flask API, MongoDB and Elasticsearch.

## Toolbox

<p>
  <img src="https://skillicons.dev/icons?i=python,pytorch,tensorflow,sklearn,opencv,ts,js,c,cpp,java&perline=10" alt="Python, PyTorch, TensorFlow, scikit-learn, OpenCV, TypeScript, JavaScript, C, C++, Java" height="44"><br>
  <img src="https://skillicons.dev/icons?i=nextjs,react,nodejs,fastapi,flask,postgres,mongodb,docker,githubactions,linux&perline=10" alt="Next.js, React, Node.js, FastAPI, Flask, PostgreSQL, MongoDB, Docker, GitHub Actions, Linux" height="44">
</p>

On-device AI: ONNX Runtime Web · WebAssembly · WebGPU · TensorFlow Lite (INT8) · TFLite Micro

<br>

<p align="center">B.Tech Computer Science, BIT Mesra · Oracle Certified Professional<br>Featured researcher, Springer Nature India Research Tour 2025</p>
