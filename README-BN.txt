মানব কল্যাণ সংস্থা — অ্যাডমিন ব্যানার স্লাইডশো

এই আপডেটে ৭টি প্রাথমিক ব্যানার ছবি আছে। ওয়েবসাইটে ছবি ৫ সেকেন্ড পরপর বদলাবে। অ্যাডমিন লগইন করে নতুন ছবি যোগ/মুছতে পারবেন; নতুন ছবি Firebase Storage-এ থাকবে এবং তালিকা Firestore settings/bannerSlides-এ সংরক্ষিত হবে।

GitHub আপলোড: index.html এবং images ফোল্ডার একসঙ্গে Repository root-এ আপলোড করতে হবে। storage.rules ও firestore-rules-snippet.txt Firebase Console-এ Rules সেট করার জন্য।

গুরুত্বপূর্ণ: অ্যাডমিনের ছবির আপলোড/মোছা কাজ করবে কেবল Firebase Storage Rules এবং Firestore settings/bannerSlides Rules প্রকাশ করার পর। বর্তমান Firestore Rules না দেখে সম্পূর্ণ Rules প্রতিস্থাপন করবেন না।
