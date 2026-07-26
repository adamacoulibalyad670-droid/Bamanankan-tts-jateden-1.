import torch
import soundfile as sf
from transformers import VitsModel, AutoTokenizer

# Available languages: bambara, boomu, dogon, pular, songhoy, tamasheq
language = "bambara"
model_id = "Bamanakan-tts"

# Load model and tokenizer
tokenizer = AutoTokenizer.from_pretrained(model_id, subfolder=f"models/{language}")
model = VitsModel.from_pretrained(model_id, subfolder=f"models/{language}")

# Set device
device = "cuda" if torch.cuda.is_available() else "cpu"
model = model.to(device)

# Synthesize speech
text = "Nin ye bamanankan nimɔrɔko ɲɛjiralan dafalen ye. Jateden minnu bɛ bɔ 0 la ka se 10 ma : 0: fu 1: kelen 2: fila (walima fla) 3: saba 4: naani 5: duuru 6: wɔɔrɔ 7: wolonwula (walima wolonwufla) 8: lajɛ 9: 1 conton la code pour les nombres entre 11 Ani 19, 11: tan ni kelen (10 Ani 1) 12: tan ni fila (10 Ani 2) 13: tan ni saba 14: tan ni naani 15: tan ni duuru16: tan ni wɔɔrɔ17: tan ni wolonwula18: tan ni seegin19: tan ni kɔnɔntɔn Tan tɔw bɛɛ kama k’a ta 30 na ka se 90 ma, an bɛ baara kɛ ni daɲɛ fɔlɔ bi- ye min bɛ tugu ɲɔgɔn kɔ ni jateden cayalen ye :20: mugan30: bisaba (Tan ka bɔ 3 la)40: binaani
50: biduuru
60: biwɔɔrɔ 
70:Biwolwula
80: Biseegin
90:Bikɔnɔntɔn
Jatedenba 100: kɛmɛ 
1 000: Bakelen (walima Wakelen walima Wagakelen) . 
1 111 : bakelen ani kɛmɛ ni tan ni kelen 
1 000000: miliyɔn kelen 
1 111111: miliyɔn kelen ani bakɛmɛ kɛmɛ ni tan ni kelen ani kɛmɛ ni tan ni kelen  
1 000000000: miliyari kelen
1 111111111: miliyari kelen ani miliyɔn kelen ni kɛmɛ ni tan ni kelen ani bakɛmɛ kɛmɛ ni tan ni kelen ani kɛmɛ ni tan ni kelen 
1 000000000000:tiriliyɔni kelen 
1 111111111111 : tiriliyɔni kelen ani miliyari kelen ni kɛmɛ ni tan ni kelen ani miliyɔn kelen ni kɛmɛ ni tan ni kelen ani bakɛmɛ ni tan ni kelen ani kɛmɛ ni tan ni kelen 
1,1% : kɛmɛsarada la kelen n'a kunkanfɛn kelen 
1%: kɛmɛsarada la kelen 
1001%: kɛmɛsarada la bakelen an'a kunkanfɛn kelen
A kɛ a ka kalan kɛ lɛrɛ la
10:30:01 : nɛgɛ kanɲɛ tan tɛmɛnen ye ni sanga bisaba ye ani segɔni kelen  
18h02:01: nɛgɛ kanɲɛ tan ni seegin tɛmɛnen ye ni sanga fila ye ani segɔni kelen 
100.000:bakɛmɛ
2026: bafila ani Mugan ni Wɔɔrɔ 
Misaliw faralen ɲɔgɔn kancogo gɛlɛnw kanWalisa ka cɛmancɛ nafaw jira, an bɛ o sariya kelen in waleya ni ni farali ye ka kɔn unit ɲɛ:25 : mugan ni duuru (20 ni 5)42 : binaani ni fila (40 ni 2) .Wolonwula biwolonwula bawolonwula bakɛmɛwolonwula An filɛ nin ye yɔrɔ minna n'an ye an sigi k'a layɛ yala an bɛ ka baara min kɛ yala a kɛlen don ka ɲɛ wa ?"
inputs = tokenizer(text, return_tensors="pt").to(device)

with torch.no_grad():
    output = model(**inputs).waveform

waveform = output.squeeze().cpu().numpy()
sample_rate = model.config.sampling_rate

# Save to file
sf.write("output.wav", waveform, sample_rate)

Bambara
text = "Nin ye bamanankan nimɔrɔko ɲɛjiralan dafalen ye. Jateden minnu bɛ bɔ 0 la ka se 10 ma kelenw tɔgɔ kɛrɛnkɛrɛnnenw bɛ yen minnu bɛ kɛ jɔli ye sigida tɔ la: 0: fu 1: kelen 2: fila (walima fla) 3: saba 4: naani 5: duuru 6: wɔɔrɔ 7: wolonwula (walima wolonwufla) 8: seegin  9: kɔnɔntɔn 
10: tan 
Jateden minnu bɛ bɔ 11 fo 19: Walasa ka jatedenw ka kode jɔ 11 ni 19  cɛ, tan (tán) bɛ tali kɛ dakun na ni daɲɛ dorokolen ye ni (o koro ye ko"ani" walima "ni"): 11: tan ni kelen (10 Ani 1) 12: tan ni fila (10 Ani 2) 13: tan ni saba 14: tan ni naani 15: tan ni duuru16: tan ni wɔɔrɔ17: tan ni wolonwula18: tan ni seegin19: tan ni kɔnɔntɔn Tan tɔw bɛɛ kama k’a ta 30 na ka se 90 ma, an bɛ baara kɛ ni daɲɛ fɔlɔ bi- ye min bɛ tugu ɲɔgɔn kɔ ni jateden cayalen ye :20: mugan30: bisaba (Tan ka bɔ 3 la)40: binaani
50: biduuru
60: biwɔɔrɔ 
70:Biwolwula
80: Biseegin
90:Bikɔnɔntɔn
Jatedenba 100: kɛmɛ 
1 000: Bakelen (walima Wakelen walima Wagakelen) . 
1 111 : bakelen ani kɛmɛ ni tan ni kelen 
1 000000: miliyɔn kelen 
1 111111: miliyɔn kelen ani bakɛmɛ kɛmɛ ni tan ni kelen ani kɛmɛ ni tan ni kelen  
1 000000000: miliyari kelen
1 111111111: miliyari kelen ani miliyɔn kelen ni kɛmɛ ni tan ni kelen ani bakɛmɛ kɛmɛ ni tan ni kelen ani kɛmɛ ni tan ni kelen 
1 000000000000:tiriliyɔni kelen 
1 111111111111 : tiriliyɔni kelen ani miliyari kelen ni kɛmɛ ni tan ni kelen ani miliyɔn kelen ni kɛmɛ ni tan ni kelen ani bakɛmɛ ni tan ni kelen ani kɛmɛ ni tan ni kelen 
1,1% : kɛmɛsarada la kelen n'a kunkanfɛn kelen 
1%: kɛmɛsarada la kelen 
1001%: kɛmɛsarada la bakelen an'a kunkanfɛn kelen 
 A kɛ a ka kalan kɛ lɛrɛ la
10:30:01 : nɛgɛ kanɲɛ tan tɛmɛnen ye ni sanga bisaba ye ani segɔni kelen
18h02:01: nɛgɛ kanɲɛ tan bi seegin tɛmɛnen ye ni sanga fila ye ani segɔni 
100.000:bakɛmɛ 
2026: bafila ani Mugan ni Wɔɔrɔ
Misaliw faralen ɲɔgɔn kancogo gɛlɛnw kanWalisa ka cɛmancɛ nafaw jira, an bɛ o sariya kelen in waleya ni ni farali ye ka kɔn unit ɲɛ:25 : mugan ni duuru (20 ni 5)42 : binaani ni fila (40 ni 2) .Wolonwula biwolonwula bawolonwula bakɛmɛwolonwula An filɛ nin ye yɔrɔ minna n'an ye an sigi k'a layɛ yala an bɛ ka baara min kɛ yala a kɛlen don ka ɲɛ wa?"

# Boomu
text = "Vunurobe wozomɛ pɛɛ, Poli we zo woro han Deeɓenu wara li Deeɓenu faralo zuun. Lo we baba a lo wara yi see ɓa Zuwifera ma ɓa Gɛrɛkela wa."

# Dogon
text = "Pɔɔlɔ, kubɔ lugo joo le, bana dɛin dɛin le, inɛw Ama titiyaanw le digɛu, Ama, emɛ babe bɛrɛ sɔɔ sɔi."

# Pular
text = "Miɗo ndaarde saabe Laamɗo e saabe Iisaa Almasiihu caroyoowo wuurɓe e maayɓe oo, miɗo ndaardire saabe gartol makko ka num e Laamu makko"

# Songhoy
text = "Haya ka se beenediyo kokoyteraydi go hima nda huukoy foo ka fatta ja subaahi ka taasi goykoyyo ngu rezẽ faridi se"

# Tamasheq
text = "Toḍă tăfukt ɣas, issăɣră-dd măssi-s n-ašĕkrĕš ănaẓraf-net, inn'-as: 'Ǝɣĕr-dd


ان شاء تطبيق تحويل النص و الأرقام إلى كلام   للغة البامبارا 

تقنية قوية لتوليد الكلام

بزمن استجابة منخفض بمخرجات طبيعية ومطالبات قابلة للتوجيه، وعلامات صوتية معبرة جديدة للتحكم الدقيق في السرد وفيها الاستنساخ الأصوات محفظة الاصوات   مع  صوت Kore zephyr Algienlba Charon Leda Puck Umbriel Zubenrlgenubi واصوات المثقفين الاديب أن يقرأ بالوقار والثبات
