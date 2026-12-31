# তক্তারচালা দাখিল মাদ্রাসা (Takterchala Dakhil Madrasah)

সম্পূর্ণ **HTML ও CSS** দিয়ে নির্মিত (শূন্য JavaScript), আধুনিক ইসলামি শিক্ষাপ্রতিষ্ঠানের উপযোগী ও **GitHub Pages**-এ সরাসরি প্রকাশযোগ্য একটি রেসপনসিভ বাংলা ওয়েবসাইট।

A dignified, modern, multi-page Bangla static website for **Takterchala Dakhil Madrasah (তক্তারচালা দাখিল মাদ্রাসা)** built with **only HTML and CSS** (strictly zero JavaScript) and structured for effortless GitHub-first updates and **GitHub Pages** hosting.

---

## পেজ ও ফাইল কাঠামো / Pages & Structure

```text
tcdm-site/
├── index.html            # হোম (টিকার, ৪-স্লাইড হিরো ক্যারোসেল, বাণী, পরিসংখ্যান, প্রিভিউ)
├── notices.html          # নোটিশ বোর্ড (:target ক্যাটাগরি ফিল্টার + <details> বিস্তারিত)
├── admission.html        # ভর্তি তথ্য (যোগ্যতা, কাগজপত্র, সময়সূচি, ফি, উপবৃত্তি, প্রিন্টযোগ্য ফরম)
├── posts.html            # প্রবন্ধ ও সাহিত্য (:target ফিল্টার ও পূর্ণাঙ্গ পাঠ মোডাল)
├── gallery.html          # ফটো গ্যালারি (:target ফিল্টার ও লাইটবক্স প্রিভিউ)
├── about.html            # আমাদের সম্পর্কে, শিক্ষাক্রম ও শিক্ষকমণ্ডলী
├── contact.html          # যোগাযোগ, অফিস সময়, ম্যাপ কার্ড ও অভিভাবক বার্তা ফরম
├── styles.css            # Emerald (#0F5132), Gold (#C59B27), Ivory (#FAF8F2) থিম ও অ্যানিমেশন
├── data/
│   └── content-schema.json # সকল নোটিশ, সময়সূচি, প্রবন্ধ, শিক্ষক ও গ্যালারির JSON স্কিমা
├── assets/
│   ├── logo.svg
│   ├── hero-slide-1.svg .. hero-slide-4.svg
│   ├── principal.svg, teacher-1.svg .. teacher-4.svg
│   └── gallery-1.svg .. gallery-8.svg
├── .nojekyll
└── README.md
```

---

## সরাসরি GitHub থেকে কনটেন্ট হালনাগাদ / How to Update Content on GitHub

প্রতিটি HTML পেজে স্পষ্ট `<!-- === EDITABLE SECTION: [NAME] === -->` কমেন্ট মার্ক দেওয়া আছে:

1. **নতুন নোটিশ যোগ করা:** `notices.html` ফাইলে `<!-- === EDITABLE SECTION: NOTICES LIST === -->` অংশে একটি নতুন `<details class="notice-entry" data-cat="admission|exam|admin">` ব্লক যুক্ত করুন। চাইলে `index.html`-এর `TOP NOTICE TICKER` এবং `HOME NOTICE PREVIEW`-তেও শিরোনামটি যোগ করুন।
2. **নতুন প্রবন্ধ বা কবিতা যোগ করা:** `posts.html` ফাইলে `<!-- === EDITABLE SECTION: POSTS & WRITINGS === -->` অংশে একটি নতুন `<article class="post-card" data-cat="ethics|essay|poem">` এবং নিচে একটি `<div id="article-X" class="modal">` যুক্ত করুন।
3. **গ্যালারিতে নতুন ছবি যোগ করা:** ছবিটি `assets/` ফোল্ডারে আপলোড করুন এবং `gallery.html`-এ নতুন `<figure class="gallery-card" data-cat="campus|classroom|events|sports">` ও সংশ্লিষ্ট লাইটবক্স ব্লক যোগ করুন।
4. **ভর্তি তথ্য বা সময়সূচি বদলানো:** `admission.html`-এ `ADMISSION ELIGIBILITY` এবং `ADMISSION TIMELINE TABLE` অংশ সম্পাদনা করুন।
5. **JSON স্কিমা সিঙ্ক রাখা:** ভবিষ্যতে GitHub Actions বা Headless CMS যুক্ত করতে চাইলে `data/content-schema.json` ফাইলটিও একসাথে আপডেট রাখুন।

---

## GitHub Pages-এ প্রকাশ / Deploy to GitHub Pages

1. রিপোজিটরিতে সব ফাইল পুশ করুন।
2. **Settings → Pages → Build and deployment → Source: Deploy from a branch** নির্বাচন করুন।
3. Branch: `main`, Folder: `/ (root)` দিয়ে **Save** করুন।
4. সব লিংক ও ছবির পাথ রিলেটিভ (`./assets/...`, `./styles.css`) হওয়ায় `https://<username>.github.io/<repo-name>/` ঠিকানায় সবকিছু নির্বিঘ্নে কাজ করবে।
