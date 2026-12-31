<p align="center">
  <img src="img/icon.png" width="96" height="96" alt="SnapGrab">
</p>

<h1 align="center">SnapGrab</h1>

<p align="center">
  YouTube, Facebook, Instagram, TikTok আর X থেকে ভিডিও ও অডিও (MP3) ডাউনলোডের Android অ্যাপ।<br>
  বিজ্ঞাপন নেই, অ্যাকাউন্ট লাগে না, সোর্স কোড খোলা।
</p>

<p align="center">
  <a href="https://abulhasanatabdullah.github.io/snapgrab-releases/"><b>⬇ ডাউনলোড পেজ</b></a>
  ·
  <a href="https://github.com/abulhasanatabdullah/snapgrab-releases/releases/latest">সর্বশেষ রিলিজ</a>
  ·
  <a href="https://www.virustotal.com/gui/file/2c1f3b253987e2df3ecf7e6b36392d43a63e514b63ea2c2326c36c3c30aa7b0b">VirusTotal: 0/66</a>
</p>

<p align="center">
  <img src="img/shot-home.jpg" width="240" alt="SnapGrab হোম স্ক্রিন">
  <img src="img/shot-browse.jpg" width="240" alt="SnapGrab ব্রাউজার">
  <img src="img/shot-dark.jpg" width="240" alt="SnapGrab ডার্ক মোড">
</p>

## কী কী আছে

- **শেয়ার করলেই ডাউনলোড** — YouTube, Facebook, Instagram, TikTok বা X-এ ভিডিও দেখতে দেখতে শেয়ার বোতামে SnapGrab বাছলেই কাজ শুরু। লিংক বসিয়েও হয়।
- **ভিডিও বা শুধু অডিও** — Full HD পর্যন্ত কোয়ালিটি, অথবা শুধু MP3। ফাইলের সাইজ নামানোর আগেই দেখা যায়।
- **পুরো প্লেলিস্ট একসাথে** — পছন্দের ভিডিওগুলো বেছে একবারেই নামানো যায়।
- **অ্যাপের ভেতরে ব্রাউজার** — সাইট খুলে ভিডিও চালান, ডাউনলোড বোতাম নিজে থেকে আসবে। Private ট্যাবও আছে।
- **ব্যাকগ্রাউন্ডে নামে** — ডাউনলোড শুরু করে অন্য অ্যাপে চলে যান, শেষ হলে ফাইল গ্যালারিতে।
- **নিজে নিজে আপডেট** — নতুন ভার্সন এলে অ্যাপ জানিয়ে দেয়, অ্যাপের ভেতর থেকেই আপডেট হয়।
- **ডার্ক মোড** — চোখের আরামের জন্য।

সব কাজ ফোনেই হয় (on-device yt-dlp), কোনো সার্ভারে লিংক পাঠানো হয় না। আপনার নাম, লিংক বা ভিডিও সংগ্রহ করা হয় না।

## ডাউনলোড

### 👉 [abulhasanatabdullah.github.io/snapgrab-releases](https://abulhasanatabdullah.github.io/snapgrab-releases/)

পেজটা খুলে **ডাউনলোড করুন** বোতামে চাপ দিন।

সরাসরি লিংক, যা সবসময় সর্বশেষ ভার্সন দেয়:
https://github.com/abulhasanatabdullah/snapgrab-releases/releases/latest/download/SnapGrab.apk

| ফাইল | কার জন্য |
|---|---|
| **`SnapGrab.apk`** | **প্রায় সবার জন্য। এটাই নিন।** |
| `SnapGrab-purono-phone-32bit.apk` | শুধু খুব পুরনো ফোনে, যদি উপরেরটা install না হয় |
| `SnapGrab-emulator-x86_64.apk` | কম্পিউটারের এমুলেটর বা Chromebook |
| `snapgrab-*-source.zip` | সোর্স কোড, ফোনে লাগে না |

Android 8.0 বা তার পরের ভার্সন লাগবে।

### Install

1. APK ফাইলটা ফোনে নামান, তারপর খুলুন।
2. ফোন "অজানা উৎস থেকে অ্যাপ install" করার অনুমতি চাইলে, যে অ্যাপ দিয়ে ফাইলটা খুলছেন (যেমন Chrome বা Files) তাকে অনুমতি দিন।
3. Install চাপুন।

Google Play Protect সতর্ক করলে: অ্যাপটা Play Store-এ নেই বলেই ওই সতর্কতা। **"আরো বিস্তারিত" → "তবুও ইনস্টল করুন"** চাপলেই হবে।

### নিরাপত্তা যাচাই

- **VirusTotal:** v0.4.5 যাচাই করা হয়েছে 31 Dec 2026-এ — ৬৬টা অ্যান্টিভাইরাসের কেউই ক্ষতিকর বলেনি ([0/66](https://www.virustotal.com/gui/file/2c1f3b253987e2df3ecf7e6b36392d43a63e514b63ea2c2326c36c3c30aa7b0b))।
- প্রতিটা release একই key দিয়ে sign করা। সেই certificate-এর SHA-256 fingerprint:

```
70:0F:C1:86:64:48:9C:F2:74:1E:39:92:7C:CE:BE:1B:6E:75:F1:BD:54:6B:24:22:DD:92:5A:D2:DC:4E:85:07
```

`apksigner verify --print-certs SnapGrab.apk` চালালে এই মানই আসার কথা। অন্য মান এলে ফাইলটা install করবেন না।

## এই repo সম্পর্কে

এই repo-তে শুধু অ্যাপের release ফাইল, ডাউনলোড পেজ (`index.html`) আর আপডেটের তথ্য (`update.json`) থাকে।

## সোর্স কোড

অ্যাপটা GNU GPL v3 license-এর অধীনে প্রকাশিত। প্রতিটা release-এর সাথে ওই ভার্সনের পূর্ণ সোর্স কোড (`snapgrab-<version>-source.zip`) দেওয়া থাকে।

অ্যাপে আরও যা ব্যবহার হয়েছে, নিজ নিজ license-সহ:
- [yt-dlp](https://github.com/yt-dlp/yt-dlp) (Unlicense)
- [youtubedl-android](https://github.com/JunkFood02/youtubedl-android) (GPL-3.0)
- [FFmpeg](https://ffmpeg.org) (GPL build; সোর্স ffmpeg.org আর youtubedl-android-এর build থেকে পাওয়া যায়)
- Plus Jakarta Sans font (SIL Open Font License)

## আমার অন্য অ্যাপ

**[OmniPlay](https://abulhasanatabdullah.github.io/omniplay-releases/)** — সম্পূর্ণ বিজ্ঞাপনহীন ভিডিও ও মিউজিক প্লেয়ার। SnapGrab দিয়ে নামানো ভিডিও সুন্দরভাবে দেখার জন্য।

---

**English:** SnapGrab is a free, ad-free Android app for downloading video and audio (MP3) from YouTube, Facebook, Instagram, TikTok, X and 1,800+ other sites — share a video to SnapGrab or paste its link, pick a quality, and the file lands in your gallery. Built on on-device yt-dlp; no account, no ads, no tracking of your name, links or videos. Download page: https://abulhasanatabdullah.github.io/snapgrab-releases/ — `SnapGrab.apk` fits almost every phone (Android 8+). Licensed under GPL-3.0; each release includes the full source of that version. Signing certificate SHA-256: `700fc18664489cf2741e39927ccebe1b6e75f1bd546b2422dd925ad2dc4e8507`.
