সুপার ইলেভেন সমবায় সমিতি — প্রাথমিক অ্যাপ
এটি একটি Offline-first PWA starter project। Android Chrome থেকে ওয়েব অ্যাপ হিসেবে ইনস্টল করা যায়। এটি এখনো Play Store APK নয় এবং Firebase project যুক্ত না করা পর্যন্ত প্রকৃত multi-device sync চালু হবে না।
চালু করা
ZIP আনজিপ করে HTTPS hosting-এ ফাইলগুলো প্রকাশ করুন (Firebase Hosting ব্যবহার করা যায়)।
Firebase Console-এ একটি project তৈরি করুন।
Authentication > Sign-in method থেকে Email/Password চালু করুন এবং প্রয়োজনীয় ব্যবহারকারীর অ্যাকাউন্ট তৈরি করুন।
Firestore Database তৈরি করুন।
app.js-এর firebaseConfig-এ নিজের Firebase Web App config বসান।
firestore.rules-এর নিয়ম deploy করার আগে production role-based access control দিয়ে শক্ত করুন।
Hosting-এ প্রকাশের পর Android Chrome-এ সাইট খুলে Install app নির্বাচন করুন।
বর্তমান প্রাথমিক ফিচার
IndexedDB-তে অফলাইন সদস্য, লেনদেন ও সেটিংস সংরক্ষণ
NID duplicate check
কেন্দ্রভিত্তিক সর্বোচ্চ সদস্য সীমা (ডিফল্ট ১২)
ভর্তি ফি ২০ + পাশবই ফি ৫০ আয় এন্ট্রি
সঞ্চয় জমা/উত্তোলন ও ঋণ কিস্তি আদায়ের প্রাথমিক এন্ট্রি
JSON ব্যাকআপ
Firebase Email/Password login scaffold এবং manual upload sync scaffold
এখনো production-ready নয়
Firebase config বসানো ও hosting/deployment
Role-based permission (admin/field-worker/member), audit trail
দুই ডিভাইসের conflict-safe bidirectional sync ও offline queue
ঋণ বিতরণ, amortization/কিস্তি schedule, insurance accounting
অনুমোদন ছাড়া Edit/Delete বন্ধ রাখা
সদস্য বাতিলের পূর্ণ শর্ত, closing lock, পূর্ণ AIS ledger/trial balance
Print-ready কেন্দ্রভিত্তিক collection sheet
Backup restore, encryption strategy, automated tests
গুরুত্বপূর্ণ হিসাব নোট
প্রতি ১০০ টাকা ঋণে ১২০ টাকা ফেরত এবং ১০ মাস মেয়াদ হলে মাসিক গড় কিস্তি ১২ টাকা। ঋণ বীমা ১ টাকা বিতরণের সময় কেটে নেওয়া হবে। প্রকৃত ঋণ বিতরণ ও কিস্তির পোস্টিং চালুর আগে সমিতির অনুমোদিত হিসাবনীতির সঙ্গে যাচাই করুন।