# bcs-practice

বিসিএস প্রস্তুতির জন্য বিষয়ভিত্তিক বই, নোট, অনুশীলনী ও প্রজেক্টের সংগ্রহ। প্রতিটি বিষয়ের উপকরণ আলাদা ফোল্ডারে রাখা হবে।

## গণিত

[গণিতের ফোল্ডার ও পড়ার নির্দেশনা](math/README.md)

- [বাংলা গণিত বই — PDF](math/BCS_Math_Bangla.pdf)
- [অফলাইনে পড়ার HTML সংস্করণ](math/BCS_Math_Bangla.html)
- [সম্পাদনাযোগ্য Markdown](math/BCS_Math_Bangla.md)

বইটিতে ৩৫ অধ্যায়, ১০৫টি সমাধানসহ উদাহরণ, ২১০টি অনুশীলনী, তিনটি মডেল টেস্ট, লিখিত প্রশ্নের সমাধান ও ১২ সপ্তাহের পড়ার পরিকল্পনা রয়েছে। HTML পড়তে ফাইলটি ডাউনলোড করে ব্রাউজারে খুলুন।

## ফোল্ডারের কাঠামো

```text
bcs-practice/
├── README.md
├── .gitignore
└── math/
    ├── README.md
    ├── BCS_Math_Bangla.pdf
    ├── BCS_Math_Bangla.html
    ├── BCS_Math_Bangla.md
    ├── build_book.py
    ├── assessments.py
    ├── book_stats.json
    └── verification.txt
```

পরবর্তীতে অন্য বিষয় বা প্রজেক্টের জন্য মূল ফোল্ডারে আলাদা ডিরেক্টরি যোগ করুন। প্রতিটির নিজস্ব README-তে ব্যবহার ও অনুশীলনের নির্দেশনা রাখুন এবং এই README-তে তার লিংক যুক্ত করুন।

## গণিতের বই পুনরায় তৈরি

Python 3 ও `markdown` প্যাকেজ প্রয়োজন।

```bash
python3 -m pip install markdown
cd math
python3 build_book.py
```

স্ক্রিপ্ট HTML, Markdown, পরিসংখ্যান ও হিসাব যাচাইয়ের ফাইল তৈরি করে। ফন্টের জন্য Noto Serif Bengali ও DejaVu Sans-এর সিস্টেম ফাইল প্রয়োজন; তাদের পথ `build_book.py`-এ আছে। PDF তৈরি করতে HTML ব্রাউজারে খুলে **প্রিন্ট / PDF** বেছে নিন।
