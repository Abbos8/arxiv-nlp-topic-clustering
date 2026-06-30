# arXiv NLP Topic Clustering

arXiv platformasidagi NLP (Natural Language Processing) sohasiga oid ilmiy maqolalarni semantik embedding va klasterlash orqali avtomatik mavzu guruhlarga ajratuvchi loyiha.

## Loyiha haqida
This project is based on examples and concepts from the book Hands-On Large Language Models by Jay Alammar & Maarten Grootendorst."
Bu loyiha quyidagi pipeline'ni amalga oshiradi:

1. **Ma'lumot yuklash** — Hugging Face'dagi [`maartengr/arxiv_nlp`](https://huggingface.co/datasets/MaartenGr/arxiv_nlp) datasetidan maqola sarlavhalari va annotatsiyalari (abstracts) yuklanadi.
2. **Embedding yaratish** — [`thenlper/gte-small`](https://huggingface.co/thenlper/gte-small) sentence-transformer modeli yordamida har bir annotatsiya 384-o'lchamli sonli vektorga (embedding) aylantiriladi.
3. **O'lchamni qisqartirish** — UMAP algoritmi yordamida embeddinglar:
   - 5 o'lchamga (klasterlash uchun)
   - 2 o'lchamga (vizualizatsiya uchun)
   qisqartiriladi.
4. **Klasterlash** — HDBSCAN algoritmi orqali maqolalar mavzu bo'yicha avtomatik klasterlarga ajratiladi.
5. **Tahlil va vizualizatsiya** — klasterlar tarkibi matn ko'rinishida tekshiriladi va scatter plot orqali grafik tasvirlanadi.

## Texnologiyalar

- Python 3.12
- [Hugging Face Datasets](https://huggingface.co/docs/datasets)
- [Sentence Transformers](https://www.sbert.net/)
- [UMAP](https://umap-learn.readthedocs.io/)
- [HDBSCAN](https://hdbscan.readthedocs.io/)
- Pandas, NumPy, Matplotlib

## O'rnatish

```bash
git clone https://github.com/<username>/<repo-name>.git
cd <repo-name>
pip install -r requirements.txt
```

## Ishlatish

`HF_TOKEN` muhit o'zgaruvchisini o'rnating (Hugging Face token kerak bo'lsa):

```bash
export HF_TOKEN="your_huggingface_token"
```

Keyin notebook'ni ishga tushiring:

```bash
jupyter notebook notebook.ipynb
```

## Natija

Loyiha natijasida arXiv NLP maqolalari avtomatik ravishda mavzu klasterlariga ajratiladi va 2D scatter plot orqali vizual tasvirlanadi — bu orqali katta hajmdagi ilmiy adabiyotda mavzular qanday taqsimlanganini tezda ko'rish mumkin.

## Litsenziya

MIT
