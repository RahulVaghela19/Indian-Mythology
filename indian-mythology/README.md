# Indian Mythology

Hindu / Bharatiya pauranik gyan ka khula (open source) website, Wikipedia jaisa lekin text ke saath uski image aur video.

## Features
- 4 section: **Granth, Puran, Ved, Articles** (Granth/Puran/Ved me alag-alag granth + adhyay/sukta, Articles me category + lekh)
- **Text select karke media jodein** (sirf owner): kisi bhi lines ko select karo, "Is text ke liye Image/Video jodein" dabao. Reader ko wo lines peele rang me dikhengi, click karne par unki image/video side panel me khulegi.
- Login system nahi hai.
- **Owner** (aap) sirf apne network (IP) se: text/image/video add, edit, delete.
- **Baaki users**: sirf padh sakte hain aur download kar sakte hain (text `.txt` me, image/video bilkul original file). Upload, edit, delete ka koi button nahi dikhta, aur server bhi in sabko block karta hai (403).
- Hindi (Devanagari) support, search, mobile friendly, dark mode.

## Chalane ka tareeka
1. Node.js 18 ya naya install karein (https://nodejs.org)
2. Is folder me terminal kholein:
   ```
   npm install
   npm start
   ```
3. Browser me kholein: http://localhost:3000

Pehli baar ek namuna (sample) Gita page ban jayega, jise aap delete kar sakte hain.

## Owner network set karna (zaroori)
Owner wahi hai jiska IP `ADMIN_IPS` me likha ho. Default sirf `localhost` (jis computer par server chal raha hai).

Windows (PowerShell):
```
$env:ADMIN_IPS="127.0.0.1,203.0.113.25"; npm start
```
Linux / Mac:
```
ADMIN_IPS="127.0.0.1,203.0.113.25" npm start
```
- Poora local network (ghar ka WiFi) allow karna ho: `ADMIN_IPS="127.0.0.1,192.168.1.*"`
- Apna public IP dekhne ke liye: google par "what is my ip".

**Hosting / VPS par (nginx, Cloudflare Tunnel jaise proxy ke peeche):** `TRUST_PROXY=1` bhi set karein, warna server ko sabka IP proxy ka dikhega. Sirf tabhi set karein jab sach me proxy ke peeche ho.

Dhyan rakhein: ghar ka internet aksar dynamic IP deta hai jo badalta rehta hai. Static IP lein, ya VPN (jaise Tailscale) use karein aur uska IP `ADMIN_IPS` me daalein.

## Anya settings (environment variables)
| Naam | Default | Matlab |
|---|---|---|
| PORT | 3000 | Port |
| ADMIN_IPS | 127.0.0.1,::1,localhost | Owner IPs (comma se alag, `192.168.1.*` bhi chalega) |
| TRUST_PROXY | (khali) | Proxy ke peeche ho to 1 |
| MAX_IMAGE_MB | 10 | Image ki max size |
| MAX_VIDEO_MB | 200 | Video ki max size |
| DATA_DIR | ./data | Database aur uploads ka folder |

## Data kahan hai
- Database: `data/mythology.db`
- Image/video: `data/uploads/`
Backup ke liye bas `data` folder copy kar lein.

## Suraksha ke baare me
- Public users ke liye koi write ya upload route khula nahi hai, isliye spam ka darr nahi.
- Owner ke liye bhi sirf JPG/PNG/GIF/WEBP aur MP4/WEBM/OGG allowed hain (SVG jaan-boojh kar band hai).
- Owner check server par hota hai, isliye koi bhi Edit/Delete API bahar se nahi chal sakti.
- Public internet par chalane se pehle HTTPS (nginx + Let's Encrypt ya Cloudflare) zaroor lagayein.

## Folder structure
```
server.js          backend (Express + SQLite)
public/index.html  page
public/style.css   design
public/app.js      frontend (reader, text-link media, forms)
data/              database + uploads (auto banta hai)
```
