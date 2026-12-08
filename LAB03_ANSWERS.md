
# LAB 03: Version Control System และ Git พื้นฐาน

## Q0
[
iT@DESKTOP-9B9IKOL UCRT64 /c/devops
$ git --version  git
git version 2.56.1.windows.1

iT@DESKTOP-9B9IKOL UCRT64 /c/devops
$ git config --list --global
init.defaulbranch=main
init.defaultbranch=main
pull.rebase=false
user.name=Suwanee
user.email=suwanee.s@rmutsvmail.com
core.editor=code --wait
]

## Q1.1
[ตอบ bมีค่า=7 เพราะคำสั่ง patch นำการเปลี่ยนแปลงจากไฟล์ change.patch มาใช้แทนค่าเดิมที่เป็น b = 5 ทำให้ไฟล์เปลี่ยนเป็นเวอร์ชันใหม่]

## Q1.2
[ตอบ 
1. Copy File: สิ้นเปลืองพื้นที่จัดเก็บ เพราะต้องคัดลอกไฟล์หรือโฟลเดอร์ทั้งหมดทุกครั้งที่สร้างเวอร์ชันใหม่ แม้แก้ไขเพียงไม่กี่บรรทัด
2. Patch: หากไฟล์ Patch สูญหาย อาจไม่สามารถประกอบ Source Code กลับไปเป็นเวอร์ชันต่าง ๆ ได้
3. ผู้บอกเหตุผลในการแก้ไข: คือผู้พัฒนา (Developer) ซึ่งเป็นผู้แก้ไขและเขียน Commit Message เพื่ออธิบายว่าแก้ไขอะไรและเพราะเหตุใด
]

## Q2.1
[ตอบ ?? = Git ยังไม่ติดตาม, A = Git เตรียมไฟล์ไว้สำหรับ Commit แล้ว]

## Q2.2
[ตอบ git diff — ถูกต้อง อธิบายการเปลี่ยนแปลงที่ยังไม่เข้า Staging Area
git diff --staged — ถูกต้อง อธิบายการเปลี่ยนแปลงที่อยู่ใน Staging Area แล้ว
Staging Area — ถูกต้อง อธิบายประโยชน์ในการเลือกสิ่งที่จะบันทึกในแต่ละ Commit ได้
]

## Q2.3
[ตอบ Commit ID เป็นรหัส Hash ที่ Git สร้างจากข้อมูลของ Commit เพื่อระบุการเปลี่ยนแปลงแต่ละครั้งโดยเฉพาะ
ใน CI/CD ใช้ระบุเวอร์ชันของ Source Code ที่กำลัง Build, Test และ Deploy ทำให้ตรวจสอบย้อนหลังได้ว่าระบบใช้โค้ดจาก Commit ใด
]

## Q3.1
[ตอบ git restore —เราใช้ยกเลิกการแก้ไขไฟล์ที่ยังไม่ได้ commit โดยคืนไฟล์กลับไปตามสถานะที่ Git บันทึกไว้
git revert —เราใช้ย้อนการเปลี่ยนแปลงจาก commit ที่ผิด โดยสร้าง commit ใหม่เพื่อยกเลิกผลของ commit เดิม
]

## Q3.2
[ตอบ หลังจากใช้คำสั่ง git revert แล้ว Commit เดิมที่ผิดพลาดยังคงอยู่ในประวัติ (git log) ไม่ได้ถูกลบหายไป เนื่องจาก git revert ทำงานโดยการสร้าง Commit ใหม่ขึ้นมาเพื่อยกเลิกหรือย้อนค่าการเปลี่ยนแปลงของ Commit ก่อนหน้า เหตุผลที่ทีม DevOps นิยมใช้ git revert มากกว่า git reset --hard บน Shared branch (Branch ที่ทำงานร่วมกัน) เพราะช่วยรักษาความสมบูรณ์ของ Commit history ไม่เป็นการลบหรือแก้ไขประวัติย้อนหลัง ซึ่งจะช่วยป้องกันปัญหาประวัติโค้ดขัดแย้งกันในทีม อีกทั้งยังช่วยเรื่อง Traceability ทำให้สามารถตรวจสอบย้อนกลับได้ตลอดเวลาว่าเคยเกิดข้อผิดพลาดอะไรขึ้นและถูกแก้ไขเมื่อไหร่ ]

## Q4.1
[ตอบ  จากการเปรียบเทียบ git log พบว่าสาเหตุที่การ Merge ทั้งสองครั้งทำงานต่างกัน 
ข้อ 4.1 (feature/multiply): เกิดเป็น Fast-forward เพราะระหว่างที่ทำงานบน Branch นี้ เส้นประวัติ (Commit History) ของ main ยังไม่มีการเปลี่ยนแปลงหรือไม่มี Commit ใหม่แทรกเข้ามา ทำให้เส้นประวัติเป็นเส้นตรงเดียวกัน Git จึงสามารถเลื่อน Pointer ของ main ไปชี้ที่ Commit ล่าสุดของ feature/multiply (รหัส 7d0050e) ได้โดยตรง
ข้อ 4.2 (feature/divide): เกิดเป็น Merge Commit เพราะระหว่างที่ทำงานบน Branch นี้ ได้มีการแก้ไขไฟล์ README และสร้าง Commit ใหม่บน main ด้วย ทำให้เส้น Commit History ของทั้งสองฝั่งแยกออกจากกัน (Diverged) Git จึงไม่สามารถเลื่อน Pointer ไปตรงๆ ได้ แต่จำเป็นต้องสร้าง Merge Commit (รหัส e7247a5) ขึ้นมาใหม่เพื่อรวมประวัติและการเปลี่ยนแปลงจากทั้งสอง Branch เข้าด้วยกัน

]

## Q4.2
[ตอบ  Conflict Markers หัวข้อย่อย <<<<<<< HEAD คือ จุดเริ่มต้นของเนื้อหาจากฝั่ง Branch ปัจจุบันที่เรากำลังทำงานอยู่ (ในที่นี้คือ main ซึ่งมีข้อความ # DevOps Lab 03 - Python Calculator)
หัวข้อย่อย ======= คือ เส้นแบ่งแยกเนื้อหาระหว่างฝั่ง Branch ปัจจุบัน (ด้านบน) กับเนื้อหาจาก Branch ที่กำลังจะถูกนำมา Merge (ด้านล่าง)
หัวข้อย่อย >>>>>>> fix/title คือ จุดสิ้นสุดของเนื้อหาจากฝั่ง Branch ที่กำลังจะ Merge เข้ามา (ในที่นี้คือ fix/title ซึ่งมีข้อความ # DevOps Lab 03 - Simple Calculator)
หัวข้อย่อย เหตุผลที่ Git ไม่สามารถเลือกชื่อที่ถูกต้องให้เองได้: เนื่องจากทั้งสอง Branch มีการแก้ไขโค้ดในบรรทัดเดียวกันแต่ให้ผลลัพธ์ต่างกัน Git ทำงานตามโครงสร้างของข้อความจึงไม่สามารถรับรู้ "เจตนา" หรือความหมายทางธุรกิจของผู้แก้ไขได้ว่าชื่อไหนคือชื่อที่ถูกต้องที่สุด จึงต้องหยุดกระบวนการ Merge เพื่อให้มนุษย์เป็นผู้ตัดสินใจเลือกเอง
]

## Q4.3
[ตอบ สามารถแบ่งการทำงานของ Pipeline ออกเป็น 2 ช่วงตามเหตุการณ์ได้ดังนี้
1. เมื่อ Push โค้ดไปยัง feature/* (ก่อนอนุญาตให้ Merge เข้า main):
หัวข้อย่อย CI (Continuous Integration) ควรทำงานอัตโนมัติเพื่อตรวจสอบคุณภาพและความถูกต้องของโค้ดเบื้องต้น เช่น การรัน Linting / Code Formatting (ตรวจไวยากรณ์และมาตรฐานการเขียนโค้ด), Build (ทดสอบคอมไพล์ว่าโค้ดไม่พัง), และรัน Unit Tests เพื่อยืนยันว่าฟีเจอร์ใหม่ทำงานได้ถูกต้องและไม่กระทบกับโค้ดส่วนเดิมก่อนที่จะอนุญาตให้ทำการ Merge (Pull Request)
2. เมื่อ Merge เข้า main แล้ว:
หัวข้อย่อย ควรมีขั้นตอนเพิ่มเติมในส่วนของ CD (Continuous Delivery / Deployment) ต่อจากการ Build และรัน Test ชุดใหญ่ (เช่น Integration Tests หรือ Security Scan) โดยจะทำการ Release (สร้าง Artifact, Package หรือ Docker Image เวอร์ชันใหม่พร้อมติด Tag) และทำการ Deploy โค้ดขึ้นสู่สภาพแวดล้อมจริง (เช่น Staging หรือ Production) โดยอัตโนมัติ

]

## Q5.1
[ตอบ Local VCS: การ Check-in ทับงานของอีกคนอาจทำให้งานเดิมสูญหาย เพราะไม่มีระบบจัดการประวัติร่วมกันระหว่างผู้ใช้
Git: ป้องกันการเขียนทับประวัติบน Remote โดยปฏิเสธ Push เมื่อพบว่ามี commit ใหม่ที่เครื่องยังไม่มี (Non-fast-forward)
ใช้ git pull --no-edit เพื่อดึงและรวมการเปลี่ยนแปลง จากนั้น Push อีกครั้ง งานของเครื่อง A อยู่ใน commit ab04933 งานของเครื่อง B อยู่ใน commit 0ce0352 และรวมกันที่ Merge Commit 4dd99ba
]

## Q5.2
[ตอบ     เพราะ Git เป็นระบบควบคุมเวอร์ชันแบบกระจาย (DVCS) โดยเมื่อ git clone จะได้รับ Repository ที่มีประวัติ commit และข้อมูล Git ที่จำเป็นมาเก็บไว้ในเครื่องของตัวเอง ไม่ได้เก็บเฉพาะไฟล์เวอร์ชันล่าสุด ถ้า GitHub ล่ม ยัง commit ได้ เพราะการ git commit เป็นการบันทึกการเปลี่ยนแปลงลงใน Local Repository ของเครื่องเรา จึงไม่จำเป็นต้องเชื่อมต่อ GitHub
แต่จะยัง git push หรือ git pull กับ GitHub ไม่ได้จนกว่าบริการจะกลับมาใช้งานได้
]

## Q6.1
[

คำสั่งที่ใช้:

```bash
git log --oneline --graph --all --decorate
```

ผลลัพธ์:

```text

iT@DESKTOP-9B9IKOL UCRT64 /c/devops/devops-lab03-367402360053 (main)
$ git log --oneline --graph --all --decorate
*   4dd99ba (HEAD -> main, origin/main, origin/HEAD) Merge branch 'main' of https://github.com/suwanees-sys/devops-lab03-367402360053
|\
| * 0ce0352 feat: เพิ่มฟังก์ชัน power (จากเครื่อง B)
* | ab04933 docs: ระบุเวอร์ชันล่าสุดใน README (จากเครื่อง A)
|/
*   99318cb (tag: v1.1.0) Merge branch 'fix/title'
|\
| * e4704f0 docs: เปลี่ยนชื่อเป็น Simple Calculator
* | 8d38c3a docs: เปลี่ยนชื่อเป็น Python Calculator
|/
*   e7247a5 Merge branch 'feature/divide'
|\
| * 5e098e7 feat: เพิ่มฟังก์ชัน divide พร้อมเทสต์
* | 9224c29 docs: เพิ่มชื่อผู้จัดทำ
|/
* 7d0050e feat: เพิ่มฟังก์ชัน multiply พร้อมเทสต์
* 1579f34 Revert "refactor: ปรับปรุง subtract"
* e216874 refactor: ปรับปรุง subtract
* 63b5cc9 (tag: v1.0.0) docs: เพิ่มวิธีรันเทสต์ใน README
* 9a23561 test: เพิ่ม unit test และ .gitignore
* 5583170 feat: เพิ่มฟังก์ชัน add และ subtract

iT@DESKTOP-9B9IKOL UCRT64 /c/devops/devops-lab03-367402360053 (main)
$

```
]

## Q6.2
[1. เวลาที่ตรวจพบข้อผิดพลาด: ใบงานข้อ 3.3 แสดงว่า Test ล้มเหลวตอนรัน python3 -m unittest ในเครื่อง ก่อนใช้ git revert ไม่ใช่ GitHub Actions ตรวจพบในตอนนั้นโดยตรง 03-ใบงานปฏิบัติการ Version Control System และ Git พื้นฐาน (2).docx

2. เงื่อนไขของ GitHub Actions: ให้อธิบายเป็นสถานการณ์สมมติของแล็บสัปดาห์ที่ 5 ว่า หาก Workflow ตั้งให้ทำงานเมื่อ Push ก็จะรัน Unit Test กับโค้ดที่ถูก Push และแสดงผลในแท็บ Actions
3. หลักฐานผู้ทำ Commit: ข้อมูล git show ที่ส่งมาถูกต้องแล้ว โดยแสดง Author, Committer, วันที่ และ Commit ID ของ e216874
หลักฐาน $ git show -s --format=fuller e216874
commit e2168740a7babc6f45f05697b2c9ee161ee73bf7
Author:     Suwanee <suwanee.s@rmutsvmail.com>
AuthorDate: Thu Dec 3 15:35:44 2026 +0700
Commit:     Suwanee <suwanee.s@rmutsvmail.com>
CommitDate: Thu Dec 3 15:35:44 2026 +0700

    refactor: ปรับปรุง subtract
]
