# SMART AUDIO MIXER PRO

Digital Audio Processing Console ในเบราว์เซอร์ รับเสียงจากมิกเซอร์หรือไมโครโฟนผ่าน USB วิเคราะห์ ปรับ EQ, Dynamics และลดความเสี่ยงเสียงหอน แล้วส่งออกลำโพง ทำงานในเครื่องทั้งหมด ไม่มี Server และไม่ส่งเสียงออกไปที่ใด

> Anti-Feedback **ลดความเสี่ยง** เสียงหอน ไม่รับประกันว่าจะไม่หอนในทุกสภาพแวดล้อม ก่อนใช้ในงานจริงให้ทดสอบกับอุปกรณ์และห้องจริงเสมอ

## เริ่มใช้งาน

1. **ติดตั้ง Node.js** 22 LTS ขึ้นไปจาก https://nodejs.org แล้วตรวจด้วย `node -v`
2. **ติดตั้ง Dependencies**: `npm install`
3. **รันบน Localhost**: `npm run dev` แล้วเปิด URL ที่แสดง (localhost ใช้ไมโครโฟนได้โดยไม่ต้องมี HTTPS)
4. **Build**: `npm run build` ผลอยู่ใน `dist/` ดูด้วย `npm run preview`

| คำสั่ง | ทำอะไร |
|---|---|
| `npm test` | Unit tests ของ DSP, Detector, Preset และอุปกรณ์ |
| `npm run test:browser` | ทดสอบใน Chrome จริงด้วยไมค์และห้องจำลอง (ต้องมี Python, `pip install playwright` และ Chrome) |
| `npm run typecheck` | ตรวจ TypeScript |
| `npm run gen:audio` | สร้างไฟล์เสียงทดสอบใหม่ |

## รุ่นไฟล์เดียว

`npm run build:single` สร้าง `single/index.html` ที่รวมทุกอย่างไว้ในไฟล์เดียว อัปโหลดไฟล์นี้ขึ้น repository แล้วตั้ง Settings > Pages > Source เป็น **Deploy from a branch** (`main`, `/ (root)`) ได้เลย ไม่ต้องมี Node.js หรือ GitHub Actions แต่ติดตั้งเป็น PWA ไม่ได้ ทดสอบการเปิดในพรีวิวและแบบ `file://` ด้วย `python3 tests/browser/embedded.py single/index.html`

## Deploy ไป GitHub Pages

**Upload ไป GitHub:** สร้าง repository เปล่าที่ https://github.com/new แล้วรันในโฟลเดอร์โปรเจกต์

```bash
git init -b main
git add .
git commit -m "SMART AUDIO MIXER PRO"
git remote add origin https://github.com/<ชื่อผู้ใช้>/<ชื่อ-repo>.git
git push -u origin main
```

**เปิด GitHub Pages:** ใน repository ไปที่ Settings > Pages แล้วตั้ง Source เป็น **GitHub Actions** จากนั้นไปที่แท็บ Actions แล้วกด Re-run หากรอบแรกไม่ผ่านเพราะยังไม่ได้เปิด Pages ทุกครั้งที่ push ไป `main` ระบบจะ test, build และ deploy ให้เอง Workflow ตั้ง Base Path ตามชื่อ repository ให้อัตโนมัติ (repository แบบ private ต้องใช้แพ็กเกจที่รองรับ Pages)

## ติดตั้งเป็น PWA

- **Chrome / Edge (Windows, macOS):** กดไอคอนติดตั้งในแถบที่อยู่
- **Android (Chrome):** เมนู ⋮ > ติดตั้งแอป
- **iPadOS (Safari):** Share > Add to Home Screen

เปิดครั้งแรกขณะออนไลน์แล้ว หลังจากนั้นใช้ออฟไลน์ได้

## เชื่อมต่อ USB Mixer

1. ลด Main และลำโพงลงสุด
2. ต่อสาย USB แล้วเปิดมิกเซอร์ บน Windows ให้ลงไดรเวอร์ของผู้ผลิตหากมี บน iPad และ Android อาจต้องใช้ USB Hub ที่มีไฟเลี้ยง
3. ตรวจว่าระบบปฏิบัติการเห็นมิกเซอร์เป็นอุปกรณ์เสียง
4. ตั้งให้มิกเซอร์ส่ง Main, Aux หรือช่องที่ต้องการออกทาง USB
5. ในโปรแกรม เลือก Input เป็นมิกเซอร์ กดเชื่อมต่อ แล้วปรับ Gain ที่มิกเซอร์ให้ Peak อยู่ราว −12 ถึง −6 dBFS
6. เลือก Output กด **Output ปิด** อ่านรายการตรวจ แล้วยืนยันเปิดเสียง ค่อย ๆ เพิ่ม Master

**ระวังลูปในมิกเซอร์:** หากส่งเสียงกลับเข้ามิกเซอร์ตัวเดิม ช่อง USB Return ต้องไม่ถูกส่งไปยัง USB Send อีก และปิด Direct Monitor เพื่อไม่ให้ได้ยินเสียงซ้อน

## แก้ปัญหา Audio Permission

| อาการ | วิธีแก้ |
|---|---|
| เบราว์เซอร์ไม่ถาม หรือขึ้นว่าไม่ได้รับอนุญาต | กดไอคอนข้างที่อยู่เว็บ > Microphone > Allow แล้วโหลดหน้าใหม่ |
| Windows | Settings > Privacy & security > Microphone เปิดให้แอป Desktop |
| macOS | System Settings > Privacy & Security > Microphone เปิดให้เบราว์เซอร์ แล้วเปิดเบราว์เซอร์ใหม่ |
| Android / iPadOS | เปิดสิทธิ์ไมโครโฟนให้เบราว์เซอร์ในการตั้งค่าของระบบ |
| เปิดผ่าน `http://192.168…` แล้วใช้ไม่ได้ | เบราว์เซอร์ให้ใช้ไมค์เฉพาะ HTTPS หรือ localhost |

## ข้อจำกัดของเบราว์เซอร์

| | เลือก Output ในโปรแกรม | หมายเหตุ |
|---|---|---|
| Chrome / Edge (Windows, macOS) | ได้ (รุ่น 110 ขึ้นไป) | แนะนำ และเป็นตัวเดียวที่ทดสอบแล้ว |
| Chrome (Android) | ขึ้นกับรุ่น | Latency มักสูงกว่า Desktop |
| Safari (macOS, iPadOS) | ขึ้นกับรุ่น | iPadOS อาจพักเสียงเมื่อสลับแอปหรือล็อกจอ |
| Firefox | ขึ้นกับรุ่น | Sample Rate ของ Input กับระบบต้องตรงกัน |

โปรแกรมตรวจความสามารถจริงของเบราว์เซอร์ให้ในหน้า "ระบบและคู่มือ" ข้อจำกัดร่วมกันของทุกเบราว์เซอร์:

- **ไม่มี ASIO** และกำหนด Buffer เป็นจำนวน sample ไม่ได้ เลือกได้เพียงระดับ เล็ก/กลาง/ใหญ่ หน้าจอจึงแสดง Latency ที่เบราว์เซอร์รายงานแทน
- มิกเซอร์หลายช่องอาจถูกส่งมาแค่ 1-2 ช่อง ขึ้นกับเบราว์เซอร์และไดรเวอร์
- เบราว์เซอร์ไม่บอกว่าอุปกรณ์ต่อแบบใด คำว่า USB มาจากการอ่านชื่อ
- แท็บที่ซ่อนอยู่อาจถูกลดความถี่การทำงาน ทำให้ **Anti-Feedback ตอบสนองช้าลง** ให้เปิดหน้าโปรแกรมไว้ด้านหน้าระหว่างงาน ส่วน DSP และ Limiter ทำงานใน Audio Thread จึงไม่ได้รับผล
- Room Analysis ให้ RT60 รวมทุกย่านความถี่ และจะแสดง “—” เมื่อข้อมูลไม่พอ แทนการเดาค่า
- ยังไม่ได้ทดสอบกับ USB Mixer รุ่นใดโดยเฉพาะ

## Audio Graph

```
Input ch 1..N > Meter > [Gain > HPF > EQ > Gate > Comp > Pan > Fader > Mute/Solo] > รวมเป็น Stereo
  > Input Gain > HPF/LPF > Graphic EQ > Parametric EQ > Anti-Feedback > Noise Gate > Compressor > De-Esser
  > Delay > Reverb > Master Volume > Output Gain > Limiter > Safety Gate > Output
```

- **Bypass** ใช้เส้นทางขนานที่ไม่ผ่านการประมวลผล สลับแบบไม่มีเสียงคลิก
- **Compressor และ Limiter เป็น AudioWorklet** ไม่ใช้ `DynamicsCompressorNode` เพราะตัวนั้นเพิ่ม Makeup Gain ให้เองและไม่รับประกันเพดาน ซึ่งขัดกับข้อกำหนดเรื่องไม่เร่งเสียงเอง
- **Limiter Ceiling ตัดยอดตลอด** แม้ปิด Limiter (เป็น sample peak ไม่ใช่ true peak)
- **เทียบ Original** ข้าม EQ, Dynamics และ Effects แต่คง Notch, Volume และ Limiter ไว้ เพื่อไม่ให้เกิดเสียงหอนตอนสลับ
- **Notch ที่ระบบใส่** เป็น Bell แคบที่ลดได้ไม่เกิน −18 dB ไม่ใช่ Notch ที่ตัดขาด

```
src/
  audio/        ไม่พึ่งพา React
    dsp/        math, FFT, ค่าเริ่มต้นและการตรวจค่า, Preset ตั้งต้น
    filters/    Biquad และ EQ response
    dynamics/   Gate, Compressor, De-Esser, Limiter
    worklets/   ตัวห่อ AudioWorklet
    analyzer/   Spectrum, Auto Optimize, Room Analysis
    feedback/   Detector และ Notch Manager
    engine/     AudioContext, Graph, Lifecycle, Safety
  services/     Controller (จุดเดียวที่ Store พบ Engine), อุปกรณ์, IndexedDB, Compatibility
  stores/  hooks/  utils/  components/  pages/
tests/unit      ทดสอบ DSP และ Logic
tests/browser   ทดสอบ Graph จริงใน Chrome
```

## พัฒนาต่อเป็น Desktop

`src/audio/dsp`, `filters`, `dynamics`, `feedback` และ `analyzer` เป็นฟังก์ชันล้วน ไม่ผูกกับเบราว์เซอร์ ลำดับที่แนะนำ:

1. **Electron ก่อน หากต้องการเร็ว:** ห่อ `dist/` ได้เลย ใช้ Chromium ตัวเดียวกับที่ทดสอบ แต่ยังได้ข้อจำกัดด้านอุปกรณ์ชุดเดิม
2. **Tauri + Rust Audio เมื่อต้องการ ASIO หรือหลายช่อง:** เขียน class ที่มี method เดียวกับ `AudioEngine` แล้วส่งคำสั่งไปยัง Rust (`cpal` รองรับ WASAPI, CoreAudio และ ASIO) เปลี่ยนที่ `services/controller.ts` จุดเดียว UI ไม่ต้องแก้
3. ย้าย DSP เป็น Rust โดยใช้ค่าคาดหวังใน `tests/unit/dsp.test.ts` เป็นเกณฑ์เทียบ
