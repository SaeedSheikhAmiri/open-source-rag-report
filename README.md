<div dir="rtl" align="right">

# استک اوپن‌سورس RAG

### The Open-Source RAG Stack: A Practical Map for Startup Data

**سعید شیخ‌امیری** · دسامبر ۲۰۲۶ · نسخهٔ ۱.۰

---

گزارشی دوزبانه دربارهٔ پلتفرم‌ها، فریمورک‌ها، مدل‌ها و ورک‌فلوی کامل RAG با ابزارهای اوپن‌سورس برای دیتای تخصصی استارتاپ: **۶۵ پروژهٔ گیت‌هاب** با ستاره، آخرین ریلیز، لایسنس و وضعیت نگهداری؛ **۱۰۰ مدل وزن‌باز** با لینک مستقیم؛ ورک‌فلوی ۰ تا ۸؛ سه استک پیشنهادی؛ تله‌های لایسنس؛ و نکات ویژهٔ فارسی.

**نسخهٔ وب فارسی:** <https://saeedsheikhamiri.github.io/open-source-rag-report/>
**English edition:** <https://saeedsheikhamiri.github.io/open-source-rag-report/en.html>

## در این گزارش چه هست؟

| # | بخش | نمونه |
|---|------|------|
| ۱ | پلتفرم‌های آماده | RAGFlow، Dify، AnythingLLM، Onyx، LightRAG، GraphRAG |
| ۲ | فریمورک‌ها | Haystack، LlamaIndex، LangChain/LangGraph، DSPy، txtai |
| ۳ | پارس و OCR | Docling، MinerU، Marker، Unstructured، PaddleOCR، MarkItDown |
| ۴ | مدل‌ها | Qwen3-Embedding، BGE-M3، Qwen3-Reranker، Qwen4، DeepSeek-V4، gpt-oss، Gemma 4 |
| ۵ | ارزیابی و مانیتورینگ | Ragas، DeepEval، Langfuse، Phoenix، Opik، Promptfoo |
| ۶ | دیتابیس برداری | Qdrant، pgvector، Milvus، Weaviate، LanceDB، Chroma |
| ۷ | ورک‌فلوی کامل | ۸ مرحله از مجموعهٔ طلایی تا استقرار و ارزیابی |
| ۸ | هشدارها | پروژه‌های آرشیوشده و راکد، AGPL، مدل‌های غیرتجاری، تلمتری |
| ۹ | ویژهٔ فارسی | نرمال‌سازی، مدل‌ها، بنچمارک‌ها و پارس PDF راست‌به‌چپ |

## فایل‌ها

| فایل | توضیح |
|------|-------|
| [`index.html`](index.html) | نسخهٔ وب فارسی (GitHub Pages) |
| [`en.html`](en.html) | English edition |
| [`report.md`](report.md) | متن خام فارسی |
| [`report-en.md`](report-en.md) | متن خام انگلیسی |
| [`models.txt`](models.txt) | لیست کامل و قابل کپی مدل‌های وزن‌باز با لایسنس و لینک |
| [`projects.csv`](projects.csv) | دادهٔ ۶۵ پروژهٔ گیت‌هاب: دسته، ستاره، آخرین push، ریلیز، لایسنس، آرشیو |
| [`report-fa.pdf`](report-fa.pdf) | PDF فارسی |
| [`report-en.pdf`](report-en.pdf) | PDF انگلیسی |
| [`build.py`](build.py) | تبدیل‌کنندهٔ Markdown به HTML دوزبانه |

## انتخاب سریع

- **سیستم کامل و آماده همین هفته:** RAGFlow
- **هستهٔ RAG داخل محصول:** Haystack 3 + Qdrant + Qwen3-Embedding-4B + Qwen3-Reranker-4B + Docling
- **ارزیابی از روز اول:** Ragas + DeepEval + Langfuse یا Opik
- **گراف دانش (بعد از اندازه‌گیری baseline):** LightRAG

## بازسازی خروجی

```bash
python3 build.py report.md index.html fa
python3 build.py report-en.md en.html en
```

## روش کار و هشدار

- همهٔ اعداد گیت‌هاب در ۳۰ دسامبر ۲۰۲۶ از GitHub API خوانده شده‌اند.
- لینک و لایسنس مدل‌ها در همان روز از Hugging Face API گرفته شده‌اند.
- ستاره معیار محبوبیت است نه کیفیت؛ پروژه‌ها را روی ۲۰ تا ۵۰ سند بدِ خودتان تست کنید.
- لایسنس‌ها و نسخه‌ها تغییر می‌کنند؛ قبل از تصمیم تجاری صفحهٔ رسمی هر پروژه را دوباره چک کنید.

</div>
