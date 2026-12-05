# Modal Form Command (Feedback)

> A /feedback slash command that opens a pop-up form with a subject field and a long message field, then receives the submission and replies. The base of any command that collects input from members.

[🌐 Live page / صفحة المشروع](https://ahmadds.qzz.io/w/modal-command)

**Language:** JavaScript  
`Discord` `Discord.js` `Slash Commands` `Modal` `Forms` `Bot` `Code`

## 🚀 Setup
1. Put the code in a `feedback.js` file inside the `commands` folder
2. In your `interactionCreate` event add: `if (i.isModalSubmit() && i.customId === 'feedback_modal') return require('./commands/feedback').modalSubmit(i);` then start with {{Run command}}
3. Use `/feedback` and the form will appear; change the texts and fields as you like

```bash
# Run command
node index.js
```

## 🚀 طريقة التشغيل
1. ضع الكود في ملف `feedback.js` داخل مجلد `commands`
2. أضف في حدث `interactionCreate`: `if (i.isModalSubmit() && i.customId === 'feedback_modal') return require('./commands/feedback').modalSubmit(i);` ثم شغّل {{أمر التشغيل}}
3. استخدم `/feedback` وستظهر النافذة؛ غيّر النصوص والحقول كما تحب

## 💻 Code

See [`feedback.js`](feedback.js).

## 📝 بالعربي

**كود أمر نموذج (Modal) للملاحظات**

أمر سلاش /feedback يفتح نافذة نموذج فيها حقل عنوان وحقل رسالة طويلة، ويستقبل الإرسال ويرد على صاحبه. أساس أي أمر استقبال بيانات من الأعضاء.

---
Made with ❤️ — more projects at https://ahmadds.qzz.io

📦 [All versions / كل الإصدارات](https://github.com/lnmx7/modal-command/releases)
