# استک اوپن‌سورس RAG: نقشهٔ کاربردی برای دیتای تخصصی استارتاپ

### پلتفرم‌ها، مدل‌ها، لایسنس‌ها و ورک‌فلوی تولید (داده‌ها: ۳۰ دسامبر ۲۰۲۶)

**سعید شیخ‌امیری · دسامبر ۲۰۲۶ · نسخهٔ ۱.۰**

[English edition](en.html) · [نسخهٔ وب](index.html) · [لیست کامل مدل‌ها](models.txt) · [دادهٔ پروژه‌ها](projects.csv)

---

> این گزارش نقشهٔ کاربردی برای بنیان‌گذاران و مهندسانی است که می‌خواهند اسناد تخصصی استارتاپ خود را با ابزارهای اوپن‌سورس به یک پایگاه دانش قابل جست‌وجو، همراه با ارجاع و قابل ارزیابی تبدیل کنند. همهٔ اعداد گیت‌هاب پایین در ۳۰ دسامبر ۲۰۲۶ از GitHub API خوانده شده‌اند. لینک و لایسنس مدل‌ها هم در همان روز از Hugging Face API گرفته شده است.

## خلاصه در یک نگاه

| اگر این را می‌خواهی... | با این شروع کن | چرا |
|---|---|---|
| یک سیستم RAG کامل و سلف‌هاست همین هفته | **RAGFlow** | بهترین پیش‌فرض برای PDF، جدول و اسکن کثیف؛ chunk viewer؛ citation؛ Apache-2.0؛ به‌شدت فعال |
| هستهٔ RAG داخل محصول خودت | **Haystack 3** یا **LlamaIndex** | پایپ‌لاین صریح و قابل دیباگ؛ evaluator داخلی؛ تعویض آزاد مدل و دیتابیس |
| اپ چت خصوصی برای تیم کوچک | **AnythingLLM** | MIT، دسکتاپ یا Docker، راه‌اندازی حداقلی |
| کانکتور سازمانی و کنترل دسترسی | **Onyx** یا **Pipeshub** | ۳۰ تا ۵۰+ منبع؛ بازیابی مبتنی بر دسترسی؛ بخشی از قابلیت‌ها پولی |
| ساخت اپ بصری با Agent | **Dify** | ورک‌فلو، پایپ‌لاین RAG و ایجنت؛ شروط لایسنس را بخوان |
| سوالات چندسندی یا multi-hop | **LightRAG** | گراف + وکتور، به‌روزرسانی تدریجی، MIT |
| استک کاملاً اوپن روی سرور خودت | Haystack + Qdrant + Docling + Qwen3-Embedding + Qwen3-Reranker + Ragas | همه OSI؛ داده از شبکه خارج نمی‌شود |

**پیش‌فرض پیشنهادی برای محصولی که روی RAG بنا می‌شود:** `Docling` (یا MinerU برای اسکن سخت) → `Haystack 3` → `Qwen3-Embedding-4B` → `Qdrant` → `Qwen3-Reranker-4B` → مدل زبانی تو → `Ragas` + `DeepEval` + `Langfuse`.

## ۱. این تحقیق چطور انجام شد

- **دادهٔ گیت‌هاب:** ستاره‌ها، فورک، آخرین push، آخرین ریلیز، لایسنس و وضعیت آرشیو با GitHub GraphQL API در **۳۰ دسامبر ۲۰۲۶** جمع شد.
- **دادهٔ مدل‌ها:** لایسنس، محبوبیت و لینک مستقیم در همان روز از Hugging Face API خوانده شد.
- **بنچمارک‌ها و گزارش‌های میدانی:** هر جا ادعایی از تست شخص ثالث آمده، لینکش در متن و بخش منابع آمده است.
- **هشدار:** ستاره معیار توجه است، نه کیفیت. پروژه‌ای با ۱۵۰ هزار ستاره می‌تواند برای دیتای تو انتخاب اشتباهی باشد. قبل از تصمیم، کاندیداها را روی ۲۰ تا ۵۰ سند بدِ خودت تست کن.

## ۲. سه لایه: پلتفرم، فریمورک، کامپوننت

اصطلاح «فریمورک RAG» مبهم است. قاطی کردن این لایه‌ها وقت ارزیابی را هدر می‌دهد:

1. **پلتفرم‌ها** (RAGFlow، Dify، Onyx، AnythingLLM) یک سیستم آمادهٔ اجرا با UI، API، ingestion و citation هستند. بیشتر تنظیم می‌کنی تا کد بزنی، و معماری و مسیر آپدیتشان را می‌پذیری.
2. **فریمورک‌ها** (Haystack، LlamaIndex، LangChain/LangGraph، DSPy) کتابخانه‌هایی هستند که import می‌کنی. سرویس، استقرار، لاگ و ارزیابی با توست.
3. **کامپوننت‌ها** مدل و زیرساخت‌اند: پارسرها، مدل‌های امبدینگ، ریرنکرها، LLM، دیتابیس برداری و ابزارهای ارزیابی.

پلتفرم سریع‌ترین راه به دموی کارکردی است. استک فریمورکی سریع‌ترین راه به محصولی است که می‌توانی کنترل، دیباگ و مهاجرت کنی.

## ۳. پلتفرم‌های آمادهٔ RAG

| پروژه | ستاره | آخرین ریلیز | لایسنس | ارزیابی |
|---|---:|---|---|---|
| [RAGFlow](https://github.com/infiniflow/ragflow) | 96.9k | v1.1.0، دسامبر ۲۰۲۶ | Apache-2.0 | فعال. قوی‌ترین پیش‌فرض برای PDF، اسکن و جدول (DeepDoc، چانک‌بندی قالبی، chunk viewer). در نسخهٔ اوپن‌سورس ACL سطح سند ندارد |
| [Dify](https://github.com/langgenius/dify) | 164.0k | 1.21.1، دسامبر ۲۰۲۶ | Apache-2.0 + شروط | فعال. builder بصری، پایپ‌لاین RAG و ایجنت. multi-tenant یا حذف لوگو مجوز کتبی می‌خواهد |
| [AnythingLLM](https://github.com/Mintplex-Labs/anything-llm) | 69.8k | v1.21.0، دسامبر ۲۰۲۶ | MIT | فعال. ساده‌ترین چت خصوصی با سند برای تیم کوچک |
| [Onyx](https://github.com/onyx-dot-app/onyx) | 34.0k | v6.0.4، دسامبر ۲۰۲۶ | MIT core + پوشهٔ ee | فعال. ۵۰+ کانکتور؛ permission sync و بخشی از API پولی است |
| [Open WebUI](https://github.com/open-webui/open-webui) | 162.5k | v0.14.3، دسامبر ۲۰۲۶ | اختصاصی (BSD + شرط برندینگ) | فعال. UI چت عالی روی مدل و دانش؛ موتور RAG کامل نیست |
| [Khoj](https://github.com/khoj-ai/khoj) | 38.6k | 2.0.0، دسامبر ۲۰۲۶ | AGPL-3.0 | فعال. دستیار شخصی و تیمی با کانکتور؛ AGPL برای SaaS مهم است |
| [PrivateGPT](https://github.com/zylon-ai/private-gpt) | 57.7k | v1.0.1، ژوئن ۲۰۲۶ | Apache-2.0 | آفلاین و لوکال؛ ریتم انتشار کندتر شده |
| [Kotaemon](https://github.com/Cinnamon/kotaemon) | 26.0k | v0.12.0، مه ۲۰۲۶ | Apache-2.0 | UI خوب doc-QA با hybrid و citation؛ از ژوئیه ۲۰۲۶ کامیتی ندارد |
| [LightRAG](https://github.com/HKUDS/LightRAG) | 41.4k | v1.5.9rc2، دسامبر ۲۰۲۶ | MIT | فعال. گراف + وکتور، به‌روزرسانی و حذف تدریجی. نتایج مستقل دقتش مختلط است؛ در برابر hybrid ساده تستش کن |
| [GraphRAG](https://github.com/microsoft/graphrag) | 37.6k | v3.3.0، اکتبر ۲۰۲۶ | MIT | مایکروسافت آن را در maintenance mode گذاشته. جست‌وجوی global گران است (صدها هزار توکن در هر سوال) |
| [Pipeshub](https://github.com/pipeshub-ai/pipeshub-ai) | 4.2k | v2.0.0، دسامبر ۲۰۲۶ | Apache-2.0 + ee | لایهٔ دانش سازمانی permission-aware؛ جامعهٔ کوچک‌تر |
| [Cognee](https://github.com/topoteretes/cognee) | 34.3k | v1.6.21، دسامبر ۲۰۲۶ | Apache-2.0 | فعال. لایهٔ حافظه/گراف دانش برای ایجنت‌ها؛ محصول چت با سند نیست |
| [FastGPT](https://github.com/labring/FastGPT) | 30.3k | v4.18.4، دسامبر ۲۰۲۶ | Apache-2.0 + شروط | builder بصری با جامعهٔ بزرگ؛ شروط لایسنس را ببین |
| [Quivr](https://github.com/The-Vibe-Company/quivr) | 39.7k | v2.29.1، دسامبر ۲۰۲۶ | MIT | مسیر محصول عوض شده؛ محصول فعلی را بسنج، نه شهرت قبلی را |
| [MaxKB](https://github.com/1Panel-dev/MaxKB) | 23.8k | v3.0.0، دسامبر ۲۰۲۶ | GPL-3.0 | builder سازمانی؛ GPL برای توزیع مجدد مهم است |
| [QAnything](https://github.com/netease-youdao/QAnything) | 14.2k | v2.0.0، ۲۰۲۴ | AGPL-3.0 | متوقف؛ آخرین push سپتامبر ۲۰۲۶ |

**بنچمارک شخص ثالث:** تست میدانی دسامبر ۲۰۲۶ روی یک مجموعهٔ ۷۲ سوالی گزارش داد Onyx (نسخهٔ MIT) Hit@5 برابر ۹۷.۲٪ و pass rate برابر ۷۷.۸٪ دارد و RAGFlow برابر ۹۰.۳٪ و ۶۶.۷٪؛ فاصلهٔ Onyx و RAGFlow داخل بازهٔ اطمینان بود. RAGFlow حدود ۴ برابر سریع‌تر بود. هر سه پلتفرم چند فایل را بی‌صدا حذف کرده بودند؛ پس بعد از ingestion تعداد فایل‌های ایندکس‌شده را با منبع مقایسه کن.

## ۴. فریمورک‌ها

| پروژه | ستاره | آخرین ریلیز | لایسنس | ارزیابی |
|---|---:|---|---|---|
| [Haystack](https://github.com/deepset-ai/haystack) | 27.3k | v3.6.0، دسامبر ۲۰۲۶ | Apache-2.0 | پایپ‌لاین صریح، ۹ evaluator داخلی، Hayhooks برای سرو REST/MCP/سازگار با OpenAI. بهترین انتخاب برای محصولی که خودت مالکشی |
| [LlamaIndex](https://github.com/run-llama/llama_index) | 53.4k | v0.14.26، نوامبر ۲۰۲۶ | MIT | بیشترین کاتالوگ اینتگریشن (۳۰۰+ بسته)؛ تمرکز تجاری شرکت حالا LlamaParse است |
| [LangChain](https://github.com/langchain-ai/langchain) + [LangGraph](https://github.com/langchain-ai/langgraph) | 151.3k + 47.0k | فعال، دسامبر ۲۰۲۶ | MIT | بهترین برای RAG ایجنتیک، اجرای بادوام و human-in-the-loop. برای یک زنجیرهٔ ساده سنگین است |
| [DSPy](https://github.com/stanfordnlp/dspy) | 39.7k | 3.5.1، دسامبر ۲۰۲۶ | MIT | بهینه‌سازی prompt و برنامهٔ RAG روی متریک؛ مجموعهٔ برچسب‌دار لازم دارد |
| [txtai](https://github.com/neuml/txtai) | 13.9k | v9.16.0، دسامبر ۲۰۲۶ | Apache-2.0 | دیتابیس امبدینگ، جست‌وجو و ورک‌فلوی LLM سبک و یکپارچه |
| [Chonkie](https://github.com/feyninc/chonkie) | 4.9k | v1.7.0، ژوئیه ۲۰۲۶ | MIT | کتابخانهٔ چانکینگ سریع و متمرکز |
| [RAGatouille](https://github.com/AnswerDotAI/RAGatouille) | 4.0k | 0.0.9، فوریه ۲۰۲۵ | Apache-2.0 | بازیابی late-interaction (ColBERT)؛ از مه ۲۰۲۵ غیرفعال |

## ۵. ورودی داده و پارس اسناد

کیفیت پارس سقف کیفیت همهٔ مراحل بعدی را تعیین می‌کند. جدولی که به یک خط عدد تبدیل شده را هیچ ریرنکر بهتری نمی‌تواند نجات دهد.

| پروژه | ستاره | آخرین ریلیز | لایسنس | نکته |
|---|---:|---|---|---|
| [Docling](https://github.com/docling-project/docling) | 72.6k | v2.159.2، دسامبر ۲۰۲۶ | MIT | انتخاب اول اوپن: layout، ترتیب خواندن، جدول، خروجی ساخت‌یافته، چانکر داخلی |
| [MinerU](https://github.com/opendatalab/MinerU) | 89.2k | 4.5.7، دسامبر ۲۰۲۶ | AGPL-3.0 | عالی روی PDF، اسکن و فرم؛ اگر سرویس عمومی بدهی AGPL مهم می‌شود |
| [Marker](https://github.com/datalab-to/marker) | 41.4k | v2.2.1، دسامبر ۲۰۲۶ | کد Apache-2.0؛ وزن مدل با شرط درآمد ۵M$ | تبدیل PDF به Markdown با کیفیت بالا روی layout پیچیده |
| [Unstructured](https://github.com/Unstructured-IO/unstructured) | 16.1k | 0.27.40، دسامبر ۲۰۲۶ | Apache-2.0 | API عنصری با پوشش فرمت بسیار متنوع؛ API میزبان مدل‌های جدیدتر دارد |
| [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) | 95.2k | v3.8.0، دسامبر ۲۰۲۶ | Apache-2.0 | OCR و ساختار سند برای زبان‌های متعدد از جمله خط فارسی/عربی |
| [MarkItDown](https://github.com/microsoft/markitdown) | 205.5k | v0.1.10، دسامبر ۲۰۲۶ | MIT | تبدیل سریع و سبک؛ OCR پیش‌فرض ندارد |

قاعدهٔ سرانگشتی: اول Docling، برای صفحاتی که خراب شد MinerU یا PaddleOCR-VL اضافه کن، و صفحه و bounding box اصلی را برای citation نگه دار.

## ۶. مدل‌ها: امبدینگ، ریرنکر، LLM، OCR و گفتار

همهٔ لینک‌های پایین به Hugging Face می‌روند. لیست کامل قابل کپی (۱۰۰ مدل، هر خط یک مدل، با لایسنس و لینک) در فایل [models.txt](models.txt) است.

### ۶.۱ مدل‌های امبدینگ

| مدل | پارامتر | لایسنس | لینک |
|---|---|---|---|
| Qwen3-Embedding-0.6B | 0.6B | Apache-2.0 | https://huggingface.co/Qwen/Qwen3-Embedding-0.6B |
| Qwen3-Embedding-4B | 4B | Apache-2.0 | https://huggingface.co/Qwen/Qwen3-Embedding-4B |
| Qwen3-Embedding-8B | 8B | Apache-2.0 | https://huggingface.co/Qwen/Qwen3-Embedding-8B |
| BGE-M3 | 568M | MIT | https://huggingface.co/BAAI/bge-m3 |
| multilingual-e5-small / base / large-instruct | 118M تا 560M | MIT | https://huggingface.co/intfloat/multilingual-e5-base |
| gte-multilingual-base | 305M | Apache-2.0 | https://huggingface.co/Alibaba-NLP/gte-multilingual-base |
| harrier-oss-v1-0.6b / 27b | 0.6B / 27B | MIT | https://huggingface.co/microsoft/harrier-oss-v1-27b |
| granite-embedding-97m / 311m-multilingual-r2 | 97M / 311M | Apache-2.0 | https://huggingface.co/ibm-granite/granite-embedding-97m-multilingual-r2 |
| Qwen3-VL-Embedding-2B / 8B (چندحالته) | 2B / 8B | Apache-2.0 | https://huggingface.co/Qwen/Qwen3-VL-Embedding-2B |
| ColPali v1.3، ColQwen2.5 v0.2 (تصویر صفحه) | 3B | MIT | https://huggingface.co/vidore/colpali-v1.3 |

نکته: Qwen3-Embedding-8B با امتیاز 70.58 در MTEB(Multilingual, v2) بالاترین مدل چندزبانهٔ Apache-2.0 است؛ harrier-oss-v1-27b با لایسنس MIT عدد 74.27 را گزارش می‌کند ولی بسیار بزرگ‌تر است. BGE-M3 از یک مدل، سه نمایش dense، sparse و multi-vector می‌دهد که hybrid را ساده می‌کند. مدل‌های Jina امبدینگ لایسنس CC BY-NC 4.0 دارند و در لیست تجاری نیامده‌اند.

### ۶.۲ ریرنکرها

| مدل | پارامتر | لایسنس | لینک |
|---|---|---|---|
| Qwen3-Reranker-0.6B / 4B / 8B | 0.6B تا 8B | Apache-2.0 | https://huggingface.co/Qwen/Qwen3-Reranker-4B |
| Qwen3-VL-Reranker-2B / 8B | 2B / 8B | Apache-2.0 | https://huggingface.co/Qwen/Qwen3-VL-Reranker-2B |
| bge-reranker-v2-m3 | 568M | Apache-2.0 | https://huggingface.co/BAAI/bge-reranker-v2-m3 |
| gte-multilingual-reranker-base | 306M | Apache-2.0 | https://huggingface.co/Alibaba-NLP/gte-multilingual-reranker-base |
| mxbai-rerank-large-v2 | 1.5B | Apache-2.0 | https://huggingface.co/mixedbread-ai/mxbai-rerank-large-v2 |
| zerank-2-reranker | - | Apache-2.0 | https://huggingface.co/zeroentropy/zerank-2-reranker |

ریرنکر پرسش و هر کاندیدا را با هم می‌خواند و معمولاً بزرگ‌ترین جهش کیفیت بعد از hybrid است. ۵۰ تا ۱۰۰ کاندیدا بگیر، ریرنک کن، ۵ تا ۱۰ تا نگه دار. در مطالعهٔ پرسش‌وپاسخ مالی ۲۰۲۶، ریرنک روی hybrid جست‌وجو Recall@5 را از ۰.۶۹۵ به ۰.۸۱۶ رساند.

### ۶.۳ مدل‌های زبانی وزن‌باز برای تولید

| مدل | اندازه | لایسنس | لینک |
|---|---|---|---|
| Qwen4-35B-A3B | 35B کل، 3B فعال | Apache-2.0 | https://huggingface.co/Qwen/Qwen4-35B-A3B |
| Qwen3.8-27B | 27B | Apache-2.0 | https://huggingface.co/Qwen/Qwen3.8-27B |
| Qwen3.6-35B-A3B | 35B-A3B | Apache-2.0 | https://huggingface.co/Qwen/Qwen3.6-35B-A3B |
| Qwen3.5-9B / 4B | 9B / 4B | Apache-2.0 | https://huggingface.co/Qwen/Qwen3.5-9B |
| Qwen3-4B-Instruct-2507 | 4B | Apache-2.0 | https://huggingface.co/Qwen/Qwen3-4B-Instruct-2507 |
| DeepSeek-V4.1-Flash | - | MIT | https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash |
| DeepSeek-V4-Pro | - | MIT | https://huggingface.co/deepseek-ai/DeepSeek-V4-Pro |
| DeepSeek-V3.2 | 685B | MIT | https://huggingface.co/deepseek-ai/DeepSeek-V3.2 |
| DeepSeek-R1 | 671B | MIT | https://huggingface.co/deepseek-ai/DeepSeek-R1 |
| GLM-5.3-Flash | - | MIT | https://huggingface.co/zai-org/GLM-5.3-Flash |
| GLM-4.7-Flash / GLM-4.7 | - | MIT | https://huggingface.co/zai-org/GLM-4.7 |
| gpt-oss-120b / 20b | 120B / 20B | Apache-2.0 | https://huggingface.co/openai/gpt-oss-120b |
| gemma-4-31B-it / 26B-A4B-it / 12B-it / E4B-it | 4B تا 31B | Apache-2.0 | https://huggingface.co/google/gemma-4-31B-it |
| Ministral-3-14B-Instruct-2512 | 14B | Apache-2.0 | https://huggingface.co/mistralai/Ministral-3-14B-Instruct-2512 |
| granite-4.2-3b / 8b / 30b | 3B تا 30B | Apache-2.0 | https://huggingface.co/ibm-granite/granite-4.2-8b |
| Olmo-3-7B-Instruct / Think | 7B | Apache-2.0 | https://huggingface.co/allenai/Olmo-3-7B-Instruct |
| MiniCPM5-2B / 15B-A2.5B | 2B / 15B-A2.5B | Apache-2.0 | https://huggingface.co/openbmb/MiniCPM5-2B |
| ERNIE-4.5-21B-A3B-Thinking | 21B-A3B | Apache-2.0 | https://huggingface.co/baidu/ERNIE-4.5-21B-A3B-Thinking |
| MiMo-V2.6-Flash-RL / MiMo-V2.5-Pro | - | MIT | https://huggingface.co/XiaomiMiMo/MiMo-V2.6-Flash-RL |
| Step-3.7-Flash | - | Apache-2.0 | https://huggingface.co/stepfun-ai/Step-3.7-Flash |

مدل‌های وزن‌باز با لایسنس اختصاصی (رایگان برای استفاده، ولی OSI نیستند؛ قبل از ساخت SaaS بخوان): Kimi-K3، MiniMax-M3، GLM-5.4، GLM-5.3، NVIDIA Nemotron 3 Super، Mistral-Large-4-1T-A52B، Tencent Hy4-flash، خانوادهٔ Llama 3.x/4، EmbeddingGemma-300m، Chandra-OCR-2 و Surya-OCR-2.5 (OpenRAIL)، و NVIDIA Nemotron-Parse-2.0 (OpenMDW-1.1).

### ۶.۴ مدل‌های OCR و پارس سند

| مدل | لایسنس | لینک |
|---|---|---|
| granite-docling-258M / granite-docling-v2-2b | Apache-2.0 | https://huggingface.co/ibm-granite/granite-docling-v2-2b |
| olmOCR-2-7B-1025 | Apache-2.0 | https://huggingface.co/allenai/olmOCR-2-7B-1025 |
| PaddleOCR-VL-1.8 / 1.6 | Apache-2.0 | https://huggingface.co/PaddlePaddle/PaddleOCR-VL-1.8 |
| DeepSeek-OCR | MIT | https://huggingface.co/deepseek-ai/DeepSeek-OCR |
| GLM-OCR | MIT | https://huggingface.co/zai-org/GLM-OCR |
| MiniCPM-OCR-1.0 | Apache-2.0 | https://huggingface.co/openbmb/MiniCPM-OCR-1.0 |
| Unlimited-OCR | MIT | https://huggingface.co/baidu/Unlimited-OCR |
| GOT-OCR-2.0-hf | Apache-2.0 | https://huggingface.co/stepfun-ai/GOT-OCR-2.0-hf |
| docling-layout-heron / docling-models | Apache-2.0 / CDLA-Permissive-2.0 | https://huggingface.co/docling-project/docling-layout-heron |

### ۶.۵ تشخیص گفتار (برای دیتای صوتی و ویدیویی)

| مدل | لایسنس | لینک |
|---|---|---|
| whisper-large-v3 / whisper-large-v3-turbo | Apache-2.0 / MIT | https://huggingface.co/openai/whisper-large-v3-turbo |
| Qwen3-ASR-1.7B / 0.6B | Apache-2.0 | https://huggingface.co/Qwen/Qwen3-ASR-1.7B |
| parakeet-tdt-0.6b-v3 | CC-BY-4.0 | https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3 |
| VibeVoice-ASR | MIT | https://huggingface.co/microsoft/VibeVoice-ASR |
| Voxtral-Mini-3B-2507 | Apache-2.0 | https://huggingface.co/mistralai/Voxtral-Mini-3B-2507 |

## ۷. ارزیابی، مانیتورینگ و دیتابیس برداری

| پروژه | ستاره | لایسنس | مناسب برای |
|---|---:|---|---|
| [Ragas](https://github.com/vibrantlabsai/ragas) | 16.7k | Apache-2.0 | متریک‌های آفلاین RAG (Context Precision/Recall، Faithfulness، Answer Relevancy) و تولید مجموعهٔ تست مصنوعی |
| [DeepEval](https://github.com/confident-ai/deepeval) | 20.5k | Apache-2.0 | تست‌های Pytest-style با آستانه در CI |
| [Langfuse](https://github.com/langfuse/langfuse) | 39.2k | MIT core | trace، مدیریت prompt و LLM-as-judge روی ترافیک واقعی |
| [Arize Phoenix](https://github.com/Arize-ai/phoenix) | 12.9k | Elastic License 2.0 (source-available) | trace و ارزیابی OpenTelemetry روی ترافیک تولید |
| [Opik](https://github.com/comet-ml/opik) | 23.7k | Apache-2.0 | جایگزین کاملاً اوپن برای Langfuse/Phoenix |
| [TruLens](https://github.com/truera/trulens) | 3.7k | MIT | داشبورد سریع RAG triad |
| [Promptfoo](https://github.com/promptfoo/promptfoo) | 29.0k | MIT | تست YAML محور prompt و مدل در CI |
| [Qdrant](https://github.com/qdrant/qdrant) | 36.2k | Apache-2.0 | دیتابیس برداری پیش‌فرض: hybrid، فیلتر metadata، عملیات ساده |
| [pgvector](https://github.com/pgvector/pgvector) | 24.2k | PostgreSQL | تیم‌هایی که از قبل Postgres دارند |
| [Milvus](https://github.com/milvus-io/milvus) | 47.0k | Apache-2.0 | مقیاس خیلی بزرگ |
| [Weaviate](https://github.com/weaviate/weaviate) | 17.0k | BSD-3-Clause | hybrid بومی |
| [LanceDB](https://github.com/lancedb/lancedb) | 12.2k | Apache-2.0 | ذخیره‌سازی برداری embedded و ستونی |
| [Chroma](https://github.com/chroma-core/chroma) | 30.0k | Apache-2.0 | پروتوتایپ و مجموعه‌های کوچک |

با یک دوجین تست دست‌نویس در DeepEval و یک اجرای Ragas روی مجموعهٔ طلایی شروع کن. وقتی کاربر واقعی آمد Langfuse یا Phoenix را اضافه کن.

## ۸. پروژه‌های آرشیوشده، متوقف و تله‌های لایسنس

**آرشیوشده:** [Verba](https://github.com/weaviate/Verba)، [Cognita](https://github.com/truefoundry/cognita)، [airweave](https://github.com/airweave-ai/airweave)، [Flowise](https://github.com/FlowiseAI/Flowise) (آرشیو اوت ۲۰۲۶). روی این‌ها نساز.

**متوقف یا در maintenance:** [R2R](https://github.com/ehl-markets/R2R) (آخرین push نوامبر ۲۰۲۵، آخرین ریلیز ژوئن ۲۰۲۵)، [RAGatouille](https://github.com/AnswerDotAI/RAGatouille) (مه ۲۰۲۵)، [QAnything](https://github.com/netease-youdao/QAnything) (ریلیز ۲۰۲۴)، [Kotaemon](https://github.com/Cinnamon/kotaemon) (از ژوئیه ۲۰۲۶ کامیت ندارد)، [Microsoft GraphRAG](https://github.com/microsoft/graphrag) (maintenance mode).

**تله‌های لایسنس:**

- **Dify** — Apache-2.0 با شروط: multi-tenant کردن یا حذف لوگو مجوز می‌خواهد.
- **Onyx** — هستهٔ MIT، ولی پوشه‌های enterprise و permission sync پولی است؛ در نسخه‌های اخیر چک لایسنس به‌صورت پیش‌فرض فعال است.
- **FastGPT** — Apache-2.0 با شروط اضافه.
- **Open WebUI** — لایسنس اختصاصی با شرط برندینگ، نه BSD خالص.
- **n8n** — Sustainable Use License (fair-code): استفادهٔ داخلی آزاد، فروش مجدد نه.
- **AGPL-3.0** — MinerU، Khoj، QAnything، MaxKB (GPL): اگر نرم‌افزار را به‌صورت سرویس شبکه بدهی، ممکن است مجبور شوی تغییرات را منتشر کنی. اگر نگرانی، به‌جایشان Docling، PaddleOCR یا PaddleOCR-VL بگذار.
- **Marker** — کد Apache-2.0 است ولی وزن‌های مدل بالای درآمد ۵ میلیون دلار لایسنس تجاری می‌خواهند.
- **مدل‌های Jina** — jina-embeddings-v3/v4 و jina-reranker-v2/v3 لایسنس CC BY-NC 4.0 دارند و استفادهٔ تجاری‌شان رایگان نیست؛ در لیست باز نیامده‌اند.
- **Gemma / Llama** — EmbeddingGemma-300m شرایط Gemma و Llama 3.x/4 لایسنس Community دارد؛ مدل‌های Gemma 4 این گزارش طبق کارت Hugging Face لایسنس Apache-2.0 دارند.
- **تلمتری** — چند فریمورک به‌صورت پیش‌فرض استفاده را گزارش می‌کنند. برای استقرار خصوصی خاموش کن: `HAYSTACK_TELEMETRY_ENABLED=False`، `RAGAS_DO_NOT_TRACK=true`، `DEEPEVAL_TELEMETRY_OPT_OUT=1`، `PHOENIX_TELEMETRY_ENABLED=false`، `PROMPTFOO_DISABLE_TELEMETRY=1`.

## ۹. تازه‌های ۲۰۲۶ که ارزش نگاه دارند

| پروژه | ستاره | نکته |
|---|---:|---|
| [Serviette](https://github.com/pathwaycom/serviette) | 58.5k | سرور RAG بدون کد که پاسخ‌ها را با اسناد همگام نگه می‌دارد؛ ۸ دیتابیس برداری؛ MIT |
| [PageIndex](https://github.com/VectifyAI/PageIndex) | 41.4k | ایندکس سند بدون وکتور و مبتنی بر استنتاج (درخت فهرست)؛ MIT؛ خوب برای اسناد بلند ساخت‌یافته |
| [RAG-Anything](https://github.com/HKUDS/RAG-Anything) | 25.9k | RAG چندحالتهٔ یکپارچه؛ MIT |
| [LEANN](https://github.com/StarTrail-org/LEANN) | 13.9k | بهترین مقالهٔ MLSys 2026؛ ادعای ۹۷٪ صرفه‌جویی حافظه؛ MIT |
| [Graphify](https://github.com/Graphify-Labs/graphify) | 166.8k | کد، داک، اسکیما و PDF را به گراف دانش برای coding agentها تبدیل می‌کند؛ Apache-2.0؛ ساخته‌شده آوریل ۲۰۲۶ |
| [llmware](https://github.com/llmware-ai/llmware) | 14.8k | پایپ‌لاین RAG سازمانی با مدل‌های کوچک تخصصی؛ Apache-2.0 |
| [HippoRAG](https://github.com/OSU-NLP-Group/HippoRAG) | 4.2k | کد پژوهشی برای بازیابی multi-hop؛ نتایج بنچمارک قوی ولی بسته‌بندی آلفا |

## ۱۰. ورک‌فلوی کامل برای دیتای تخصصی استارتاپ

```
Ingest -> Parse -> Normalize -> Chunk -> Embed -> Hybrid Index
       -> Retrieve (top 50-100) -> Rerank (top 5-10) -> Generate + Citations
       -> Evaluate / Trace -> Feedback -> Re-index
```

### مرحلهٔ ۰ — اول مجموعهٔ طلایی بساز

۵۰ تا ۱۰۰ سوال واقعی از حوزهٔ خودت بنویس، هر کدام با پاسخ درست و چانک یا صفحه‌ای که آن را اثبات می‌کند. سوالاتی هم اضافه کن که پاسخشان در مجموعه نیست. baseline بدون retrieval را ثبت کن: در یک بنچمارک عمومی، مدل پاسخ بدون بازیابی فقط از ۵.۶٪ سوالات قبول شد. بدون این مجموعه نمی‌توانی مدل، چانکینگ یا prompt را مقایسه کنی.

### مرحلهٔ ۱ — ورودی و پارس

- PDF، Word، Excel و اسکن: RAGFlow DeepDoc یا Docling. اسکن و فرم سخت: MinerU یا PaddleOCR-VL.
- منابع سازمانی (Drive، Notion، Slack، Confluence، Jira): Onyx، Pipeshub یا کانکتور خودت.
- metadata را نگه دار: منبع، صفحه، بخش، تاریخ، دپارتمان، ACL، نسخه. حذف و dedup را از روز اول طراحی کن.
- بعد از هر ingestion تعداد فایل‌های ایندکس‌شده را با منبع مقایسه کن؛ هر پلتفرم در بنچمارک دسامبر ۲۰۲۶ چند فایل را بی‌صدا حذف کرده بود.

### مرحلهٔ ۲ — نرمال‌سازی

برای فارسی: یکسان‌سازی ی/ک عربی به فارسی، نیم‌فاصله (ZWNJ)، اعداد فارسی و عربی، اعراب و علائم. متن خام را برای citation دست‌نخورده نگه دار.

### مرحلهٔ ۳ — چانکینگ

- چانک ساختارآگاه بر اساس مسیر heading، نه پنجرهٔ ثابت کورکورانه.
- جدول‌ها را کامل نگه دار؛ جدول را از وسط سطر نشکن.
- ۲۵۶ تا ۵۱۲ توکن با ۱۰ تا ۲۰٪ هم‌پوشانی به‌عنوان نقطهٔ شروع.
- در فرم‌ها شناسهٔ رکورد (شمارهٔ قرارداد، شمارهٔ پرونده) را در همهٔ چانک‌ها تکرار کن؛ وگرنه heading chunker نام کشتی را از شمارهٔ پرونده جدا می‌کند.
- Contextual retrieval (یک فراخوانی LLM به‌ازای هر چانک برای جای‌گذاری در سند) را فقط بعد از اندازه‌گیری baseline ارزان «عنوان + مسیر heading» اضافه کن؛ در مطالعهٔ ۲۰۲۶ سودش روی بازیاب hybrid قوی کم بود.

### مرحلهٔ ۴ — امبد و ایندکس

Qwen3-Embedding-4B (یا BGE-M3 برای dense + sparse از یک مدل) در Qdrant یا pgvector. بردار dense و sparse، metadata و فیلترها را ذخیره کن. نسخهٔ مدل امبدینگ را همراه ایندکس ثبت کن؛ تغییرش یعنی امبد کردن دوبارهٔ همه‌چیز.

### مرحلهٔ ۵ — بازیابی و ریرنک

hybrid (dense + BM25/sparse) با ادغام RRF، ۵۰ تا ۱۰۰ کاندیدا، بعد cross-encoder reranker (Qwen3-Reranker-4B یا bge-reranker-v2-m3) تا ۵ تا ۱۰ تا. ریرنک تاخیر اضافه می‌کند، پس p50 و p95 را اندازه بگیر.

### مرحلهٔ ۶ — تولید با citation

دمای پایین، citation اجباری، دستور صریح «اگر در منابع نبود بگو نمی‌دانم»، و خروجی JSON ساخت‌یافته برای محصول. شناسهٔ چانک‌های بازیابی‌شده را کنار پاسخ نگه دار تا هر ادعا به صفحه‌اش برگردد.

### مرحلهٔ ۷ — ارزیابی و مشاهده‌پذیری

- بازیابی: Recall@k، Hit@k، MRR، nDCG.
- تولید: Faithfulness، Answer Relevancy، pass rate.
- عملیات: تاخیر p50/p95، هزینهٔ هر کوئری، نرخ از دست دادن بازیابی، نرخ «نمی‌دانم».
- ابزار: Ragas و DeepEval آفلاین و در CI؛ Langfuse، Phoenix یا Opik برای trace زنده؛ بازبینی انسانی نمونه‌ای هر هفته.

### مرحلهٔ ۸ — بهره‌برداری

ایندکس تدریجی، upsert با هش محتوا، حذف، کش، chunk viewer برای بازبینی انسانی، ثبت بازخورد کاربر، و re-index نسخه‌بندی‌شده هنگام تغییر مدل امبدینگ یا چانکر.

### فقط اگر baseline جواب نداد

- سوالات کلی و موضوعی روی کل مجموعه: LightRAG، یا global search مایکروسافت GraphRAG روی مجموعهٔ ثابت.
- سوالات multi-hop: HippoRAG 2 (پژوهشی) یا LightRAG.
- اسناد چندحالته: RAG-Anything، بازیابی تصویر صفحه با ColPali/ColQwen، یا Qwen3-VL-Embedding.
- بازیابی ایجنتیک: LangGraph با human-in-the-loop.
- تک‌سند بلند: خلاصه‌های RAPTOR-style در یک پیاده‌سازی فعال.

## ۱۱. استک‌های پیشنهادی

**الف. مسیر سریع (۱ تا ۲ هفته).** RAGFlow در Docker با endpoint سازگار با OpenAI یا vLLM. UI، API، بازبینی چانک و citation آماده است. یک مرحلهٔ نرمال‌سازی فارسی قبل از ingestion اضافه کن.

**ب. استک محصولی (پیشنهادی).** پارسر Docling یا MinerU + Haystack 3 + Qwen3-Embedding-4B + Qdrant + Qwen3-Reranker-4B + vLLM (Qwen4-35B-A3B، Qwen3.8-27B، DeepSeek-V4.1-Flash یا gpt-oss-120b) + Ragas/DeepEval + Opik یا Langfuse + FastAPI/Hayhooks. هر لایه اوپن‌سورس و قابل تعویض است.

**ج. سازمانی با کنترل دسترسی.** اگر کانکتور و permission سطح سند می‌خواهی Onyx یا Pipeshub؛ وگرنه RAGFlow به‌علاوهٔ لایهٔ فیلتر ACL خودت، چون RAGFlow اوپن‌سورس اشتراک در سطح dataset دارد نه ACL سطح سند.

**د. گراف یا چندحالته (بعد از baseline).** LightRAG برای بازیابی گراف دانش، RAG-Anything یا ColPali برای تصویر صفحه. آن را با همان مجموعهٔ طلایی در برابر hybrid ساده بسنج و فقط اگر برتری فراتر از نویز بود نگه دار.

## ۱۲. نکات ویژهٔ فارسی

- اکوسیستم گیت‌هاب RAG فارسی کوچک است. [sadrmanesh/persian-rag](https://github.com/sadrmanesh/persian-rag) (۲ ستاره، MIT، v0.5.0، نوامبر ۲۰۲۶) ساخت‌یافته‌ترین ابزار است: نرمال‌سازی فارسی، لودر PDF و DOCX، ترمیم متن معکوس PDF، hybrid BM25 + dense، ریرنکر BGE و citation. به‌عنوان مرجع پیاده‌سازی استفاده کن، نه وابستگی سخت.
- گزینه‌های امبدینگ برای تست: Qwen3-Embedding-4B/8B، BGE-M3، multilingual-e5-base/large، harrier-oss-v1. در MIRACL fa dev، multilingual-e5-base عدد 0.7657 nDCG@10 در برابر 0.7461 برای e5-small گرفت.
- گزینه‌های ریرنک: Qwen3-Reranker-4B، bge-reranker-v2-m3، gte-multilingual-reranker-base.
- روی MIRACL-fa و PQuAD و بعد روی مجموعهٔ طلایی خودت ارزیابی کن. امتیاز عمومی جای ارزیابی درون‌حوزه‌ای را نمی‌گیرد.
- گروه‌های تست: رسمی در برابر محاوره‌ای، نیم‌فاصله، اعداد و نسخه‌ها، نام محصول با حروف لاتین داخل متن فارسی، نفی («مجاز است» در برابر «مجاز نیست»)، و سوالات چندبخشی.
- پارس: PDFهای فارسی اغلب راست‌به‌چپ‌اند و ممکن است به ترتیب بصری معکوس بیرون بیایند؛ تشخیص و ترمیم کن، یا از PaddleOCR-VL / MinerU استفاده کن که layout را بهتر می‌فهمند.

## ۱۳. توصیهٔ نهایی

اگر همین هفته یک سیستم کارکردی می‌خواهی، **RAGFlow** را بالا بیاور. اگر RAG بخش هستهٔ محصولت می‌شود، روی **Haystack 3 + Qdrant + Qwen3-Embedding-4B + Qwen3-Reranker-4B + Docling** بساز، با **Ragas، DeepEval و Langfuse/Opik** از روز اول. مجموعهٔ طلایی و حلقهٔ ارزیابی تو بیشتر از انتخاب بین فریمورک‌ها کیفیت نهایی را تعیین می‌کند.

## منابع

- دادهٔ GitHub API برای همهٔ مخازن، ۳۰ دسامبر ۲۰۲۶.
- کارت مدل و لایسنس Hugging Face API، ۳۰ دسامبر ۲۰۲۶.
- مقایسهٔ فریمورک‌های RAG، VDF AI، اکتبر ۲۰۲۶: https://vdf.ai/blog/best-rag-frameworks/
- کتابخانه در برابر سرور، MenuAgentic، سپتامبر ۲۰۲۶: https://menuagentic.com/blogs/llamaindex-vs-haystack-vs-ragflow-vs-r2r/
- تست میدانی Onyx در برابر RAGFlow و Dify و AnythingLLM، prasad.tech، سپتامبر ۲۰۲۶: https://prasad.tech/blog/knowledge-layer-connecting-ai-to-company-docs/
- مقایسهٔ پلتفرم‌های RAG اوپن‌سورس، DeployOpen: https://deployopen.com/comparisons/private-ai/compared/open-source-rag-platforms-compared
- مقایسهٔ پارسرهای سند (Docling، Marker، MinerU، Unstructured)، revisit.tech، نوامبر ۲۰۲۶: https://revisit.tech/blog/document-parsing-for-rag-in-2026-revisit-docling-unstructured-and-marker-before-you-feed-another-pdf-to-your-ai-pipeline/
- بنچمارک ۱۴ پارسر روی RAG، Jimmy Nguyen، نوامبر ۲۰۲۶: https://jimmytoan.com/technology/pdf-parsers-rag-answers
- contextual retrieval و late chunking، Balazs Csorba، اکتبر ۲۰۲۶: https://balazscsorba.com/blog/contextual-retrieval-late-chunking
- اول بازیاب را ارتقا بده (arXiv 2603.23533)، ۲۰۲۶: https://arxiv.org/html/2603.23533
- LightRAG در برابر GraphRAG و HippoRAG، Ivan Bardak، دسامبر ۲۰۲۶: https://bardak.ai/posts/lightrag-vs-graphrag
- مقایسهٔ ابزارهای ارزیابی RAG، Metarix، نوامبر ۲۰۲۶: https://metarix.io/rag-evaluation-tools
- بهترین مدل‌های امبدینگ، The AI Rankings، دسامبر ۲۰۲۶: https://theairankings.com/best-embedding-models/
- مستندات و بنچمارک‌های persian-rag: https://sadrmanesh.github.io/persian-rag/
- آموزش جامعهٔ RAG فارسی با BGE-M3 و Qdrant: https://github.com/Hamed-Adham/Tutorial_RAG_project
