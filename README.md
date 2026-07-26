# Bamanankan TTS Jateden 1.0
تطبيق تحويل النص إلى كلام المتقدم للغة البامبارا

**Bamanankan Text-to-Speech (TTS) - Advanced Speech Synthesis Application**

---

## 🎯 نظرة عامة | Overview

تطبيق متخصص لتحويل النصوص المكتوبة باللغة البامبارا إلى كلام طبيعي وعالي الجودة بتقنيات متقدمة وقدرات تحكم دقيقة.

An advanced text-to-speech application designed specifically for the Bamanankan language, delivering natural, high-quality speech synthesis with precise control capabilities.

---

## ✨ الميزات الرئيسية | Key Features

### 🚀 أداء عالي | High Performance
- **زمن استجابة منخفض** - Fast response times for real-time speech generation
- **معالجة فعّالة** - Optimized processing for quick text-to-speech conversion
- **إنتاجية عالية** - Handle multiple requests efficiently

### 🎙️ جودة صوتية طبيعية | Natural Audio Quality
- **مخرجات طبيعية** - Natural-sounding speech synthesis
- **نطق دقيق** - Accurate pronunciation of Bamanankan words and phrases
- **ديناميكية صوتية** - Dynamic and expressive audio output
- **استنساخ الأصوات** - Voice cloning and speaker adaptation capabilities

### 🎛️ تحكم دقيق | Precise Control
- **مطالبات قابلة للتوجيه** - Directive prompts for custom speech generation
- **علامات صوتية معبرة** - Expressive voice markers for detailed narration control
- **التحكم في السرد** - Fine-grained control over narrative delivery
- **إعدادات قابلة للتخصيص** - Customizable parameters for speech characteristics

### 📖 الوقار والثبات | Dignified & Stable Reading
- **نطق محترم** - Dignified and respectful speech delivery
- **استقرار صوتي** - Consistent and stable voice output
- **أسلوب احترافي** - Professional narration style
- **موثوقية عالية** - Reliable and dependable performance

---

## 🛠️ التكنولوجيا | Technology Stack

```
- Advanced Neural Network Architecture (VITS)
- Bamanankan Language Processing Engine
- Real-time Audio Synthesis
- Voice Adaptation & Cloning Framework
- Custom Prosody Control System
- Multi-language Support (Bambara, Boomu, Dogon, Pular, Songhoy, Tamasheq)
```

---

## 🚀 البدء السريع | Quick Start

### المتطلبات | Requirements
- Python 3.8+
- PyTorch
- Transformers library
- soundfile
- Dependencies (see requirements.txt)

### التثبيت | Installation

```bash
git clone https://github.com/adamacoulibalyad670-droid/Bamanankan-tts-jateden-1.
cd Bamanankan-tts-jateden-1.
pip install -r requirements.txt
```

### الاستخدام الأساسي | Basic Usage

```python
import torch
import soundfile as sf
from transformers import VitsModel, AutoTokenizer

# تحديد اللغة
language = "bambara"
model_id = "Bamanakan-tts"

# تحميل النموذج والمحلل اللغوي
tokenizer = AutoTokenizer.from_pretrained(model_id, subfolder=f"models/{language}")
model = VitsModel.from_pretrained(model_id, subfolder=f"models/{language}")

# تعيين الجهاز
device = "cuda" if torch.cuda.is_available() else "cpu"
model = model.to(device)

# تحويل النص إلى كلام
text = "Nin ye bamanankan nimɔrɔko ɲɛjiralan dafalen ye"
inputs = tokenizer(text, return_tensors="pt").to(device)

with torch.no_grad():
    output = model(**inputs).waveform

waveform = output.squeeze().cpu().numpy()
sample_rate = model.config.sampling_rate

# حفظ الملف الصوتي
sf.write("output.wav", waveform, sample_rate)
```

---

## 📋 اللغات المدعومة | Supported Languages

| اللغة | الكود |
|------|------|
| البامبارا (Bambara) | `bambara` |
| بومو (Boomu) | `boomu` |
| دوغون (Dogon) | `dogon` |
| فولار (Pular) | `pular` |
| سونغاي (Songhoy) | `songhoy` |
| تاماشق (Tamasheq) | `tamasheq` |

---

## 📊 الخصائص الرئيسية | Key Characteristics

| الميزة | الوصف |
|-------|--------|
| **جودة الصوت** | 24kHz, 16-bit PCM |
| **زمن الاستجابة** | < 500ms |
| **دقة النطق** | تقديم حروف البامبارا بدقة عالية |
| **استقرار الصوت** | ثابت وموثوق |
| **دعم الأرقام** | تحويل الأرقام والنسب المئوية |
| **دعم الوقت** | تحويل صيغ الوقت والتاريخ |

---

## 🔧 أمثلة الاستخدام | Usage Examples

### مثال 1: نص بسيط بالبامبارا
```python
text = "Jateden ni Bamanankan"
inputs = tokenizer(text, return_tensors="pt").to(device)
output = model(**inputs).waveform
sf.write("output1.wav", output.squeeze().cpu().numpy(), 24000)
```

### مثال 2: نص يحتوي على أرقام
```python
text = "Kɛmɛsarada la bakelen ani kɛmɛ"  # مائة وواحد وعشرون
inputs = tokenizer(text, return_tensors="pt").to(device)
output = model(**inputs).waveform
sf.write("output2.wav", output.squeeze().cpu().numpy(), 24000)
```

### مثال 3: نص مع صيغ الوقت
```python
text = "Nɛgɛ kanɲɛ tan tɛmɛnen ye ni sanga bisaba ye ani segɔni kelen"
inputs = tokenizer(text, return_tensors="pt").to(device)
output = model(**inputs).waveform
sf.write("output3.wav", output.squeeze().cpu().numpy(), 24000)
```

### مثال 4: معالجة دفعات
```python
texts = [
    "Nin ye bamanankan nimɔrɔko ɲɛjiralan dafalen ye",
    "Jateden minnu bɛ bɔ 0 la ka se 10 ma",
    "Bamanankan dɔɔ jateden ɲɛ falen ye"
]

for i, text in enumerate(texts):
    inputs = tokenizer(text, return_tensors="pt").to(device)
    with torch.no_grad():
        output = model(**inputs).waveform
    sf.write(f"output_{i}.wav", output.squeeze().cpu().numpy(), 24000)
```

---

## 🎯 حالات الاستخدام | Use Cases

- 📚 **التعليم والتدريب** - Educational content and training materials
- 🎙️ **البث الإذاعي** - Radio broadcasting and podcasts
- ♿ **إمكانية الوصول** - Accessibility for visually impaired users
- 📱 **تطبيقات الهاتف الذكي** - Mobile applications
- 🎮 **الألعاب والترفيه** - Gaming and entertainment
- 🏢 **التطبيقات التجارية** - Business applications and IVR systems

---

## 🤝 المساهمة | Contributing

نرحب بمساهماتكم! يرجى:
1. Fork المشروع
2. إنشاء فرع للميزة الجديدة (`git checkout -b feature/amazing-feature`)
3. Commit التغييرات (`git commit -m 'Add amazing feature'`)
4. Push إلى الفرع (`git push origin feature/amazing-feature`)
5. فتح Pull Request

---

## 📄 الترخيص | License

هذا المشروع مرخص تحت رخصة MIT - انظر ملف LICENSE للتفاصيل.

---

## 📞 التواصل | Contact

للأسئلة والاستفسارات، يرجى:
- **فتح مشكلة جديدة**: [Create an Issue](https://github.com/adamacoulibalyad670-droid/Bamanankan-tts-jateden-1./issues)
- **المناقشات**: [Discussions](https://github.com/adamacoulibalyad670-droid/Bamanankan-tts-jateden-1./discussions)

---

## 🙏 الشكر والتقدير | Acknowledgments

شكر خاص لـ:
- مجتمع البامبارا والتراث اللغوي الأفريقي
- مكتبة Hugging Face Transformers
- فريق المساهمين والمختبرين

---

## 📚 المراجع | References

- [Hugging Face Transformers Documentation](https://huggingface.co/docs/transformers/)
- [VITS: A Conditional Variational Autoencoder for Speech Synthesis](https://arxiv.org/abs/2106.06103)
- [Bamanankan Language Resources](https://en.wikipedia.org/wiki/Bambara_language)

---

**Bamanankan TTS Jateden 1.0** - تحويل النصوص إلى كلام بثقة وأناقة وحكمة

*Making Bamanankan voice technology powerful, accessible, and respectful*
