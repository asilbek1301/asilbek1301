<p align="center">
  <img src="assets/hero.svg" width="100%" alt="Alan (Otanazarov Asilbek, 박서준). Full-Stack, DevOps, Agentic and AI engineer based in Gyeonggi-do, Korea." />
</p>

<br>

<img src="assets/h-web.svg" width="100%" alt="01 · Software Engineering" />
<br><br>

<img src="assets/s-lamemoria.svg" width="100%" alt="La Memoria: 24k lines of TypeScript, 60 GraphQL operations, 12 NestJS modules, 3 languages" />

<p>
<a href="http://la-memoria.io/"><img src="https://img.shields.io/badge/LIVE-la--memoria.io-3f9a76?style=for-the-badge&labelColor=0a1310" alt="LIVE la-memoria.io" /></a>
<a href="https://github.com/asilbek1301/la-memoria"><img src="https://img.shields.io/badge/CODE-api-1f3a30?style=for-the-badge&labelColor=0a1310&logo=github&logoColor=efe9dc" alt="CODE api" /></a>
<a href="https://github.com/asilbek1301/la-memoria-next"><img src="https://img.shields.io/badge/CODE-web-1f3a30?style=for-the-badge&labelColor=0a1310&logo=github&logoColor=efe9dc" alt="CODE web" /></a>
</p>

Planning a pre-wedding photoshoot in Korea means messaging studio after studio to ask about prices. **La Memoria puts it all in one place:** studios list Pearl, Gold and Diamond packages with clear prices, and couples filter by city and style, read reviews and reserve a date in a few steps. I designed and built it end to end.

<table>
  <tr>
    <td valign="top" width="50%"><b>What it does</b>
      <ul>
      <li>Sign-up with JWT and Google OAuth</li>
      <li>Three roles: Couple, Studio and Admin</li>
      <li>Search and filters by city, style and price</li>
      <li>Reservation requests confirmed by the studio</li>
      <li>Real-time chat and notifications</li>
      <li>Likes, follows and comments</li>
      <li>Nightly ranking of packages and studios</li>
      </ul>
    </td>
    <td valign="top" width="50%"><b>How it's built</b>
      <ul>
      <li>NestJS + GraphQL monorepo: API server and batch server</li>
      <li>Role-based guards and DTO validation on every input</li>
      <li>Server-side state machine: only valid reservation status changes</li>
      <li>Batch server ranks everything at 01:00, away from the API</li>
      <li>Next.js + Apollo Client with cached queries, i18n in EN / KO / RU</li>
      <li>Docker Compose behind NGINX on a Linux server</li>
      </ul>
    </td>
  </tr>
</table>

<p>
  <img src="https://img.shields.io/badge/NestJS-0f1d18?style=flat-square&logo=nestjs&logoColor=d9a441" alt="NestJS" />
  <img src="https://img.shields.io/badge/GraphQL-0f1d18?style=flat-square&logo=graphql&logoColor=d9a441" alt="GraphQL" />
  <img src="https://img.shields.io/badge/MongoDB-0f1d18?style=flat-square&logo=mongodb&logoColor=d9a441" alt="MongoDB" />
  <img src="https://img.shields.io/badge/Next.js-0f1d18?style=flat-square&logo=nextdotjs&logoColor=d9a441" alt="Next.js" />
  <img src="https://img.shields.io/badge/Apollo-0f1d18?style=flat-square&logo=apollographql&logoColor=d9a441" alt="Apollo" />
  <img src="https://img.shields.io/badge/MUI-0f1d18?style=flat-square&logo=mui&logoColor=d9a441" alt="MUI" />
  <img src="https://img.shields.io/badge/SCSS-0f1d18?style=flat-square&logo=sass&logoColor=d9a441" alt="SCSS" />
  <img src="https://img.shields.io/badge/i18next-0f1d18?style=flat-square&logo=i18next&logoColor=d9a441" alt="i18next" />
  <img src="https://img.shields.io/badge/Socket.IO-0f1d18?style=flat-square&logo=socketdotio&logoColor=d9a441" alt="Socket.IO" />
  <img src="https://img.shields.io/badge/Docker-0f1d18?style=flat-square&logo=docker&logoColor=d9a441" alt="Docker" />
  <img src="https://img.shields.io/badge/NGINX-0f1d18?style=flat-square&logo=nginx&logoColor=d9a441" alt="NGINX" />
</p>

<br>

<img src="assets/s-fioro.svg" width="100%" alt="Fioro: 6.1k lines of TypeScript, 24 routes, 5 store screens, 7 admin pages" />

<p>
<a href="http://201.18.219.23:7044/"><img src="https://img.shields.io/badge/LIVE-store-3f9a76?style=for-the-badge&labelColor=0a1310" alt="LIVE store" /></a>
</p>

Small clothing shops often sell through social media posts and DMs, so customers can't see what's in stock or follow their order. **Fioro gives the shop one clean online store**, and gives the owner an admin panel to run it.

<table>
  <tr>
    <td valign="top" width="50%"><b>What it does</b>
      <ul>
      <li>5 categories with search by name</li>
      <li>Product pages with up to 5 photos, size and color</li>
      <li>Cart that survives a refresh; free shipping from ₩50,000</li>
      <li>Order tracking: Paused → In process → Finished</li>
      <li>Loyalty points for members</li>
      <li>Size rules: clothes XS–XXL, shoes 245–275 mm</li>
      </ul>
    </td>
    <td valign="top" width="50%"><b>How it's built</b>
      <ul>
      <li>Express + TypeScript: Router → Controller → Service → Model</li>
      <li>One codebase serves the REST API and the EJS admin panel</li>
      <li>JWT cookies for customers, MongoDB sessions for admins</li>
      <li>React 18 storefront with Redux Toolkit and MUI</li>
      <li>Image uploads with Multer, request logs with Morgan</li>
      <li>Deployed with PM2 and a shell deploy script</li>
      </ul>
    </td>
  </tr>
</table>

<p>
  <img src="https://img.shields.io/badge/React-0f1d18?style=flat-square&logo=react&logoColor=d9a441" alt="React" />
  <img src="https://img.shields.io/badge/Redux_Toolkit-0f1d18?style=flat-square&logo=redux&logoColor=d9a441" alt="Redux Toolkit" />
  <img src="https://img.shields.io/badge/TypeScript-0f1d18?style=flat-square&logo=typescript&logoColor=d9a441" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Express-0f1d18?style=flat-square&logo=express&logoColor=d9a441" alt="Express" />
  <img src="https://img.shields.io/badge/MongoDB-0f1d18?style=flat-square&logo=mongodb&logoColor=d9a441" alt="MongoDB" />
  <img src="https://img.shields.io/badge/MUI-0f1d18?style=flat-square&logo=mui&logoColor=d9a441" alt="MUI" />
  <img src="https://img.shields.io/badge/PM2-0f1d18?style=flat-square&logo=pm2&logoColor=d9a441" alt="PM2" />
  <img src="https://img.shields.io/badge/Linux-0f1d18?style=flat-square&logo=linux&logoColor=d9a441" alt="Linux" />
</p>

<br>

<img src="assets/h-ai.svg" width="100%" alt="02 · AI Engineering" />
<br><br>

<img src="assets/s-jaydarigpt.svg" width="100%" alt="JaydariGPT: 1.1B parameters at 4-bit, 0.1% of weights trained, 2.2 MB adapter, loss 1.52 to 1.16" />

<p>
<a href="https://github.com/asilbek1301/jaydariGPT"><img src="https://img.shields.io/badge/CODE-jaydariGPT-1f3a30?style=for-the-badge&labelColor=0a1310&logo=github&logoColor=efe9dc" alt="CODE jaydariGPT" /></a>
</p>

**I fine-tuned TinyLlama 1.1B into an instruction-following model on a free Colab GPU.** The base model is shrunk to 4 bits and frozen. Only a thin LoRA adapter learns, so the whole result fits in 2.2 MB.

<table>
  <tr>
    <td valign="top" width="50%"><b>What it does</b>
      <ul>
      <li>Follows instructions instead of asking questions back</li>
      <li>Trained on 7,000 cleaned Alpaca instructions</li>
      <li>Token accuracy 61% → 70% after 2 epochs</li>
      <li>The model that writes answers in Jaydari RAG</li>
      </ul>
    </td>
    <td valign="top" width="50%"><b>How it's built</b>
      <ul>
      <li>4-bit NF4 quantization with bitsandbytes, compute in bfloat16</li>
      <li>LoRA r = 8, α = 16 on <code>q_proj</code> / <code>v_proj</code> in all 22 blocks</li>
      <li>1.13M trainable of 1.1B weights (0.1%)</li>
      <li>TRL SFTTrainer, 3,500 steps, lr 5e-5 → 0, on a T4</li>
      </ul>
    </td>
  </tr>
</table>

<p>
  <img src="https://img.shields.io/badge/Python-0f1d18?style=flat-square&logo=python&logoColor=d9a441" alt="Python" />
  <img src="https://img.shields.io/badge/PyTorch-0f1d18?style=flat-square&logo=pytorch&logoColor=d9a441" alt="PyTorch" />
  <img src="https://img.shields.io/badge/Transformers-0f1d18?style=flat-square&logo=huggingface&logoColor=d9a441" alt="Transformers" />
  <img src="https://img.shields.io/badge/PEFT-0f1d18?style=flat-square&logo=huggingface&logoColor=d9a441" alt="PEFT" />
  <img src="https://img.shields.io/badge/TRL-0f1d18?style=flat-square&logo=huggingface&logoColor=d9a441" alt="TRL" />
  <img src="https://img.shields.io/badge/Colab-0f1d18?style=flat-square&logo=googlecolab&logoColor=d9a441" alt="Colab" />
</p>

<br>

<img src="assets/s-rag.svg" width="100%" alt="Jaydari RAG: 384-dimension embeddings, 5 nearest chunks, 0.35 minimum score, 151 chunks in the demo index" />

<p>
<a href="https://github.com/asilbek1301/jaydari_rag"><img src="https://img.shields.io/badge/CODE-jaydari_rag-1f3a30?style=for-the-badge&labelColor=0a1310&logo=github&logoColor=efe9dc" alt="CODE jaydari_rag" /></a>
</p>

**A FastAPI service that answers questions about a code project and shows where each answer came from.** When retrieval is weak, it honestly answers "not in the docs" instead of guessing. I also applied it as **Mentora**, an assistant that answers a new teammate's questions from the team's docs.

<table>
  <tr>
    <td valign="top" width="50%"><b>What it does</b>
      <ul>
      <li><code>POST /ingest-path</code>: turns a project folder into searchable vectors</li>
      <li><code>POST /query</code>: answers one question with the right code</li>
      <li>Every answer comes back with its source files and scores</li>
      <li>Re-ingesting updates chunks instead of duplicating them</li>
      </ul>
    </td>
    <td valign="top" width="50%"><b>How it's built</b>
      <ul>
      <li>Code-aware chunking at imports, functions and classes</li>
      <li>all-MiniLM-L6-v2 embeddings stored in Qdrant (cosine)</li>
      <li>Stable ids: uuid5(path, index, sha1(text))</li>
      <li>Uses code only if the question names the project and the best score is ≥ 0.35</li>
      <li>JaydariGPT generates at temperature 0.2</li>
      </ul>
    </td>
  </tr>
</table>

<p>
  <img src="https://img.shields.io/badge/Python-0f1d18?style=flat-square&logo=python&logoColor=d9a441" alt="Python" />
  <img src="https://img.shields.io/badge/FastAPI-0f1d18?style=flat-square&logo=fastapi&logoColor=d9a441" alt="FastAPI" />
  <img src="https://img.shields.io/badge/Pydantic-0f1d18?style=flat-square&logo=pydantic&logoColor=d9a441" alt="Pydantic" />
  <img src="https://img.shields.io/badge/Qdrant-0f1d18?style=flat-square&logo=qdrant&logoColor=d9a441" alt="Qdrant" />
  <img src="https://img.shields.io/badge/sentence--transformers-0f1d18?style=flat-square&logo=huggingface&logoColor=d9a441" alt="sentence-transformers" />
  <img src="https://img.shields.io/badge/PyTorch-0f1d18?style=flat-square&logo=pytorch&logoColor=d9a441" alt="PyTorch" />
</p>

<br>

<img src="assets/s-freshscan.svg" width="100%" alt="FreshScan: 13.6k training images, 100% test accuracy, 0.4 ms per image, 16 minutes to train" />

<p>
<a href="https://github.com/asilbek1301/fresh_scan"><img src="https://img.shields.io/badge/CODE-fresh_scan-1f3a30?style=for-the-badge&labelColor=0a1310&logo=github&logoColor=efe9dc" alt="CODE fresh_scan" /></a>
</p>

**Takes a photo of an apple, banana or orange and says whether it's fresh or rotten**, then recommends what to do: keep it, or put it in the compost bin.

<table>
  <tr>
    <td valign="top" width="50%"><b>What it does</b>
      <ul>
      <li>6 classes: fresh / rotten × apple, banana, orange</li>
      <li>Confidence score for every prediction</li>
      <li>Keep-or-compost recommendation</li>
      <li>100% on the 2,698-image test set</li>
      </ul>
    </td>
    <td valign="top" width="50%"><b>How it's built</b>
      <ul>
      <li>YOLOv8n-cls (1.45M params) fine-tuned from ImageNet weights</li>
      <li>13,599 Kaggle images at 224 × 224 with RandAugment</li>
      <li>10 epochs, batch 32, AdamW, lr 0.001</li>
      <li>Evaluated with top-1 accuracy and a confusion matrix</li>
      </ul>
    </td>
  </tr>
</table>

<p>
  <img src="https://img.shields.io/badge/Python-0f1d18?style=flat-square&logo=python&logoColor=d9a441" alt="Python" />
  <img src="https://img.shields.io/badge/PyTorch-0f1d18?style=flat-square&logo=pytorch&logoColor=d9a441" alt="PyTorch" />
  <img src="https://img.shields.io/badge/Ultralytics_YOLOv8-0f1d18?style=flat-square" alt="Ultralytics YOLOv8" />
  <img src="https://img.shields.io/badge/Kaggle-0f1d18?style=flat-square&logo=kaggle&logoColor=d9a441" alt="Kaggle" />
  <img src="https://img.shields.io/badge/Colab-0f1d18?style=flat-square&logo=googlecolab&logoColor=d9a441" alt="Colab" />
</p>

<br>

<img src="assets/s-vision.svg" width="100%" alt="Real-time computer vision: 80 object classes, 3.1M parameters, 2 live detectors" />

<p>
<a href="https://github.com/asilbek1301/computer_vision"><img src="https://img.shields.io/badge/CODE-computer_vision-1f3a30?style=for-the-badge&labelColor=0a1310&logo=github&logoColor=efe9dc" alt="CODE computer_vision" /></a>
</p>

<table>
  <tr>
    <td valign="top" width="50%"><b>What it does</b>
      <ul>
      <li>Colors the exact pixels of every object in a live webcam feed</li>
      <li>Labels each object with its class and confidence</li>
      <li>Finds faces and eyes and boxes them in real time</li>
      <li>Press Q to close the camera safely</li>
      </ul>
    </td>
    <td valign="top" width="50%"><b>How it's built</b>
      <ul>
      <li>YOLO26n-seg nano model, 80 COCO classes</li>
      <li>OpenCV for capture, display and key input</li>
      <li>Haar cascade classifiers on grayscale frames</li>
      <li>Each app is one short Python script</li>
      </ul>
    </td>
  </tr>
</table>

<p>
  <img src="https://img.shields.io/badge/Python-0f1d18?style=flat-square&logo=python&logoColor=d9a441" alt="Python" />
  <img src="https://img.shields.io/badge/OpenCV-0f1d18?style=flat-square&logo=opencv&logoColor=d9a441" alt="OpenCV" />
  <img src="https://img.shields.io/badge/YOLO-0f1d18?style=flat-square" alt="YOLO" />
  <img src="https://img.shields.io/badge/PyTorch-0f1d18?style=flat-square&logo=pytorch&logoColor=d9a441" alt="PyTorch" />
</p>

<br>

<p align="center">
  <img src="assets/claude-md.svg" width="49%" alt="How I work: business rules on the server, small checked layers, batch jobs apart from the API, agents with clear rules and a decision log" />
  <img src="assets/path.svg" width="49%" alt="Path: Daegu Haany University, Unical, IT Investments Center, Ambolt AI, TOPIK II Level 6" />
</p>
