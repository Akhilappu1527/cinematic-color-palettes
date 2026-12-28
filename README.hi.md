# सिनेमाई रंग-पैलेट

[English](README.md)

डार्क फ़ैंटेसी पोस्टरों और वीडियो की कलर ग्रेडिंग के लिए तैयार रंग-पैलेट।
इनमें हेक्स कोड, रंगों का अनुपात और टेक्स्ट के लिए रंग चुनने की सलाह है।
इनका आधार Red Sun की विशिष्ट शैली है: गहरे लाल रंग, गर्माहट लिए आइवरी
टेक्स्ट और हल्के सुनहरे उभार।

## पैलेट

- [Red Sun](palettes/red-sun.md) — डार्क फ़ैंटेसी की विशिष्ट शैली
- [Ashen Kingdom](palettes/ashen-kingdom.md) — फीके रंगों वाले खंडहर और धुंध
- [Golden Door](palettes/golden-door.md) — अँधेरे के बीच दिव्य प्रकाश
- [Monk Dawn](palettes/monk-dawn.md) — नारंगी वस्त्र, बर्फ़ और लाल आसमान
- [Neon Noir](palettes/neon-noir.md) — नीयॉन रोशनी वाली सड़कें और गहरी शहरी छायाएँ

## रंगों का अनुपात

60 प्रतिशत मुख्य गहरा रंग, 30 प्रतिशत सहायक रंग और 10 प्रतिशत उभार देने
वाला रंग। इन पैलेट में टेक्स्ट के लिए लगभग हमेशा आइवरी (#F5EFE0) या हल्का
सुनहरा (#D9B36A) चुनें। लाल चित्र पर शुद्ध लाल टेक्स्ट और गहरे चित्र पर
काला टेक्स्ट कभी न रखें।

मशीन से पढ़े जा सकने वाले डेटा के लिए देखें [palettes.json](palettes.json)।
इसके साथ [cinematic-poster-video-editing](https://github.com/Akhilappu1527/cinematic-poster-video-editing) भी देखें।

## अपने एक्सपोर्ट की जाँच

जाँच के लिए ज़रूरी पैकेज इंस्टॉल करें और गुणवत्ता जाँच चलाएँ:

```bash
pip install -r requirements.txt
poster-check export.mp4 --loudness --motion
```

विवरण: [docs/using-poster-check.md](docs/using-poster-check.md)।

## लाइसेंस

MIT.
