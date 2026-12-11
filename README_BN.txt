EBRAHIM AI SIGNAL PRO — Live Market Analysis v1.1

এই Android Studio project Twelve Data API থেকে সাধারণ Forex pair-এর candle data এনে EMA 9/21, RSI(14), MACD দিয়ে নিয়মভিত্তিক BUY/SELL/WAIT signal হিসাব করে।

সেটআপ:
1. ZIP extract করুন।
2. Android Studio > Open > এই project folder নির্বাচন করুন।
3. Gradle sync শেষ করুন।
4. ফোনে USB debugging চালু করে Run করুন, অথবা emulator ব্যবহার করুন।
5. Twelve Data (https://twelvedata.com/) থেকে নিজের API key নিন।
6. অ্যাপে API key লিখে pair ও timeframe বেছে Analysis চাপুন।

গুরুত্বপূর্ণ সীমাবদ্ধতা:
- API key ব্যবহারকারীর নিজের; অ্যাপে key ডিভাইসেই input করা হয়, project source-এ hardcode করা নেই।
- Free API plan-এর request/credit limit থাকতে পারে।
- এই অ্যাপ সাধারণ Forex market feed ব্যবহার করে; Quotex OTC feed নয়। OTC chart-এর সঙ্গে দাম/সময় আলাদা হতে পারে।
- এটি rule-based technical indicator analysis; machine-learning AI নয়, লাভের নিশ্চয়তা নেই।
- BUY/SELL কোনো আর্থিক পরামর্শ নয়। প্রথমে demo/paper trading-এ যাচাই করুন।
- কোনো Quotex login, password, cookie বা account access নেয় না; trade auto-execute করে না।
