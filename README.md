# SautiLume Open

**SautiLume** (from Kiswahili *sauti*, "voice", and *lume*, "light") is a voice-first, privacy-first health assistant for people who cannot easily read a screen or a label: blind and visually impaired people, elderly people managing long-term medicines, people who cannot read, and people too sick or tired to type. It works in English and Kiswahili, starting in Kenya.

This repository holds the parts of SautiLume that we are releasing as public goods, so that anyone can use, check and build on them.

## Why SautiLume exists

A blind teenager in Kitui should not have to ask a classmate to read her prescription aloud. An elderly man with diabetes should not have to guess what "1 x 2 x 30/7" means. Today, understanding your own medicines and test results usually depends on someone else's eyes, and that costs people their privacy and their independence.

SautiLume began in 2019 as volunteer work with learners at Kitui Comprehensive School for the Blind, and has been built since 2024 together with blind users, teachers, caregivers and clinicians. About 300 people have used it so far. Our principle is simple: nothing about people with disabilities should be built without them.

## What SautiLume does

- Answers health questions by voice, from an offline library of 424 answers in English and Kiswahili
- Explains how to take medicines, including the shorthand that prescriptions are written in
- Recognises danger signs and points people to nearby clinics, hospitals, mental health services and gender-based violence support centres
- Starts listening the moment it is opened, with no menus to navigate
- Is being extended to feature phones through a short code with a voice call-back

## How privacy works

SautiLume is built to keep nothing about the person speaking unless they choose otherwise.

- **Zero storage by default.** Questions are answered and then discarded. We do not build profiles of users.
- **Offline first.** The answer library runs on the phone, so most questions never leave the device.
- **The user decides.** Future features such as a medicine tracker will keep data only on the user's own phone, with one spoken command to delete everything.
- **Private results.** Sensitive information, such as a lab result, will prompt the user to put in earphones first.

## What is in this repository now

| Folder | What it is | Status |
|---|---|---|
| `dictionary/` | Prescription shorthand dictionary: abbreviations used on Kenyan prescriptions and labels (OD, BD, TDS, PRN, 3/7 and many more), each with its plain-English and Kiswahili meaning and safety notes | First draft, under pharmacist and Kiswahili review |

The dictionary is provided as `shorthand.csv` (easy to open in Excel) and `shorthand.json` (easy to use in code). Every entry has a `review_status`. Only entries marked `reviewed` should be relied on.

## What will be opened next

As SautiLume grows, we will publish these here as well:

1. A **dose reader** that turns a written instruction such as "1 tab TDS x 5/7" into a clear spoken sentence
2. A **clinician-reviewed library** of plain-language explanations for common lab tests
3. Open code for a **private on-phone health vault** and medicine tracker
4. A **synthetic prescription test set** for checking that readers like ours get it right
5. A **country-pack toolkit**, so a ministry, NGO or disability organisation elsewhere can swap in its own medicines register, shorthand, languages and referral directory

The full SautiLume application is not in this repository yet. It will be opened in stages, as each part is reviewed and safe to release. See [ROADMAP.md](ROADMAP.md).

## Important safety notice

SautiLume and this dictionary give general health information. They do not replace a pharmacist, nurse or doctor. Always follow the instructions on your own prescription, and ask a health worker if anything is unclear. If a dose or instruction in this dictionary differs from what your health worker told you, follow your health worker.

Not every SautiLume answer has yet been independently reviewed by clinicians. Independent clinical review of the full answer library is under way and is one of our main goals.

## Contributing

We especially welcome:

- **Pharmacists and clinicians** who can review dictionary entries or suggest shorthand we have missed
- **Kiswahili speakers**, and speakers of Kikamba, Dholuo, Kikuyu and Kalenjin, who can improve the spoken wording
- **Blind and visually impaired users** who can tell us what is confusing when it is read aloud

Open an issue, or write to us at wkigathi@sautilumeltd.com.

## Licence

- Code in this repository is released under the MIT Licence (see [LICENSE](LICENSE)).
- The dictionary and documentation are released under Creative Commons Attribution 4.0 (see [LICENSE-DATA.md](LICENSE-DATA.md)).

## Who we are

SautiLume is built by SautiLume Ltd, Kenya, led by Dr. Wanjirũ Kigathi (pharmacist, health economist and digital health specialist), with Dr. Elizabeth Wamicha (AI Product and Responsible AI Lead), Esther Bikeri (Accessibility and User Testing Lead) and Jane Waruguru (spoken language and schools lead).
