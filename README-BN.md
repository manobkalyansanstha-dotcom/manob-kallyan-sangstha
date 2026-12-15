# মানব কল্যাণ সংস্থা — GitHub Pages Website

এই প্যাকেজে ওয়েবসাইটের মূল ফাইল `index.html` রাখা হয়েছে। অফিসিয়াল লোগো ও বড় হিরো/ব্যানার ছবি HTML-এর ভেতরেই সংযুক্ত আছে; আলাদা ছবি ফাইল লাগবে না।

## GitHub Pages-এ প্রকাশ
1. GitHub-এ সাইন ইন করে **New repository** চাপুন।
2. Repository name দিন `manob-kallyan-sangstha`। Public নির্বাচন করুন এবং Create repository চাপুন।
3. **Add file → Upload files** থেকে `index.html` আপলোড করে **Commit changes** চাপুন।
4. Repository-র **Settings → Pages** খুলুন।
5. **Deploy from a branch** নির্বাচন করুন; Branch `main` এবং folder `/(root)` দিয়ে Save করুন।
6. কিছুক্ষণ পরে Pages-এর ঠিকানা দেখা যাবে: `https://YOUR-USERNAME.github.io/manob-kallyan-sangstha/`।

## Firebase সংযোগ সম্পর্কে
এই HTML-এ আগের `msk2024` Firebase Web App config রাখা হয়েছে। GitHub Pages শুধু ওয়েবসাইটের ফাইল প্রকাশ করে; Firebase Authentication, Firestore এবং Storage-এর নিরাপত্তা Rules আলাদাভাবে Firebase Console-এ ঠিক থাকতে হবে। Expenses ও ব্যক্তিগত সদস্য-তথ্য যেন জনসাধারণ পড়তে না পারে তা Rules দিয়ে নিশ্চিত না করে বাস্তব তথ্য প্রকাশ করবেন না।

## গুরুত্বপূর্ণ
- এটি GitHub Pages-এ আপলোডের জন্য প্রস্তুত ওয়েবসাইট ফাইল; GitHub অ্যাকাউন্টে নিজে থেকে আপলোড বা প্রকাশ করা হয়নি।
- Firebase-এ থাকা আগের ডেটা এই প্যাকেজে কপি করা হয়নি; একই Firebase project ব্যবহার করার জন্য config রাখা হয়েছে।
- প্রকাশের পর সাইটের URL ও Firebase Rules পরীক্ষা করতে হবে।


## নতুন স্বয়ংক্রিয় ব্যানার স্লাইডার
- হোমপেজের বড় ব্যানারটি প্রতি ৫ সেকেন্ডে নিজে নিজে পরিবর্তন হয়।
- অ্যাডমিন প্যানেল থেকে গ্যালারিতে যোগ করা ছবিগুলো ব্যানার স্লাইডারেও দেখা যাবে (সর্বোচ্চ ১২টি)।
- আগের/পরের বাটন ও নিচের ডট দিয়ে ছবিগুলো হাতে বদলানো যায়।
- এই আপডেটটি আগের Firebase কনফিগারেশন ও সংগঠনের লোগো অক্ষুণ্ণ রেখে করা হয়েছে।
