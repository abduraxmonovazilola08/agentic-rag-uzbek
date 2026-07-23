# Agentic RAG with LangGraph

PDF yoki TXT hujjat ustida ishlaydigan, savol-javob beruvchi agentic RAG (Retrieval-Augmented Generation) tizimi. LangGraph asosida qurilgan, hujjatlarni baholaydi, javobni hujjatga asoslanganligini tekshiradi va javob sifatini o'z-o'zi nazorat qiladi.

## Xususiyatlar

- **PDF va TXT** formatidagi hujjatlarni qabul qiladi
- **Lokal, ko'p tilli embedding** (`intfloat/multilingual-e5-small`) — embedding uchun hech qanday API kaliti kerak emas
- **DeepSeek V4 Flash** — javob generatsiyasi va baholash uchun LLM
- **Agentic tekshiruvlar** — har bir javob quyidagi bosqichlardan o'tadi:
  1. Hujjatlarni qidirish (retrieve)
  2. Topilgan hujjatlarning savolga tegishliligini baholash (grade)
  3. Javob generatsiyasi (generate)
  4. Javobning hujjatga asoslanganligini tekshirish (hallucination check)
  5. Javob sifatini baholash (answer quality check)
- **Qayta urinish chegarasi** (`MAX_RETRIES`) — javob sifatsiz chiqsa, tizim qayta generatsiya qiladi, lekin cheksiz aylanmaydi
- **Gradio interfeysi** — brauzer orqali interaktiv savol-javob

## Talablar

- Google Colab (yoki Jupyter muhiti)
- [DeepSeek API kaliti](https://platform.deepseek.com)

## Ishga tushirish

1. Notebook'ni Google Colab'da oching
2. Barcha katakchalarni tepadan boshlab, ketma-ket ishga tushiring
3. **Cell 2**da so'ralganda DeepSeek API kalitingizni kiriting
4. **Cell 5**da o'zingizning PDF yoki TXT faylingizni yuklang
5. Oxirgi katakchalar Gradio orqali jonli chat interfeysini ochadi

## Sozlamalar (Cell 3)

| O'zgaruvchi | Ma'no | Standart qiymat |
|---|---|---|
| `MODEL_NAME` | DeepSeek modeli | `deepseek-v4-flash` |
| `CHUNK_SIZE` | Hujjat bo'lagi uzunligi | `1000` |
| `CHUNK_OVERLAP` | Bo'laklar orasidagi qoplanish | `150` |
| `TOP_K` | Har bir savolga qaytariladigan hujjat soni | `8` |
| `MAX_RETRIES` | Javob qoniqarsiz bo'lsa, qayta urinishlar chegarasi | `3` |

> **Eslatma:** `TOP_K`ni oshirish retrieval sifatini yaxshilaydi, lekin har bir savolga ko'proq LLM chaqiruvi (grading bosqichida) talab qiladi.

## Ma'lum cheklovlar

- Embedding modeli (`multilingual-e5-small`) kichik va tez, lekin juda katta/murakkab hujjatlarda ba'zan tegishli parchani to'liq topa olmasligi mumkin — shunday holatda `TOP_K`ni oshiring yoki savolni aniqroq shakllantiring
- DeepSeek'ning "thinking" rejimi structured output (grading) bilan mos kelmagani uchun o'chirilgan (`extra_body={"thinking": {"type": "disabled"}}`)

## Litsenziya

Shaxsiy/o'quv loyihasi.S
