RANA MOTOR  -  LR SOFTWARE
SSG Softech Solution

LAPTOP PAR CHALANE KE STEPS (Windows)
1. Python 3.10 ya naya install karein (python.org) - "Add Python to PATH" zaroor tick karein.
2. ZIP ko extract karein.
3. run.bat par double-click karein. Pehli baar internet chahiye (2-5 minute).
   Notepad khulega: GEMINI_API_KEY daalkar save karein (voice ke liye), Notepad band karein.
4. Browser mein http://localhost:8501 khulega. Pehli baar apna password banayein.
5. "Shortcut to Desktop.bat" se desktop par icon ban jaata hai.

PEHLI BAAR YE CHECK KAREIN (Company Details page)
- Pehla LR No.: abhi 475 rakha hai (photo wali LR ka number). Book mein jo agla number ho wo daalein.
- Bank details khaali hain. Bharne par bill par chhapengi.
- Digital signature ki photo yahin se lagti hai (LR aur bill dono par).
- Bill number RM/1 se shuru hai, prefix aur number yahin badlein.

NAYA LR
- Sirf LR No. aur Tanker No. bharkar bhi LR save, PDF aur Print ho jaata hai. Baaki baad mein Saved LR > Edit se bharein.
- Mic mein bolein, ya voice file daalein, ya haath se bharein. Consignor, Consignee, From, To aur Tanker ke
  dropdown purane LR se bharte hain. Party ka address aur GSTIN ek baar daalne par yaad rehta hai.
- Tanker No. daalte hi us gaadi ke Owner / Driver ka naam aur mobile pichhli LR se aa jaata hai.
- Weight mein unit likhein: 25 MT, 500 KG, 40 quintal ya Fixed. Charged weight alag ho to alag likhein;
  Freight = Charged weight x Rate (Charged khaali ho to Actual x Rate).
- LR par Freight ki jagah "AS PER BILL" chhapta hai, jaisa chhapi hui LR mein hai. Rakam chhapni ho to form mein
  "LR par Rate aur Freight ki rakam chhapein" tick karein. Rakam software, bill aur reports mein hamesha rehti hai.
- Invoice No., Value, E-Way Bill, PO, Delivery at aur Remarks Description ke khaane mein neeche chhapte hain (jo bhare hon).

TANKER REPORT
- Menu > Tanker Report. Tanker number chunein: us gaadi ke saare LR dikhenge. PDF, Excel aur Print teeno hain.
- Driver ko deni ho to "Bhada / amount" ka tick hata dein.

BAAKI
- Saved LR / Saved Bills: list mein line par click karein, phir Edit, PDF ya Print.
- Bill: ek ya kai LR ka ek bill. "GST (RCM 5%)" chunein to tax table chhapti hai (total mein nahi judta), "Non GST" mein tax nahi chhapta.
  Party ka GST / Non GST Parties page par ek baar set karein, bill mein apne aap aayega.
- Parties, LR Register (Excel), Reports (Day-wise, Month-wise, LR Details Excel), Password.
- Backup: menu > Backup se poora data ek file mein lein, aur usi se wapas (Restore) karein. Hafte mein ek baar zaroor lein.

ONLINE CHALANA HO (Streamlit Cloud)
- Folder ki saari files GitHub par daalein (.github folder aur logo.png bhi). secrets.toml aur lr.db kabhi nahi.
- LR surakshit rakhne ke liye SUPABASE_SETUP.txt karein. Table ka naam: lr_rana
- App ka naam rana-motor rakhein; alag naam ho to keep_awake.py mein link badlein.
- QR se LR kholne ke liye Company Details mein "App ka online link" bharein.
- Online mein signature.png GitHub par hi daalein; app se upload ki photo restart par hat jaati hai.
