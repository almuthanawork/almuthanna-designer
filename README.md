# AlMuthanna Designer

سكل تصميم بوستات LinkedIn بهوية المثنى — مبني على بحث عميق لـ 56 عنصر تصميمي.

## المحتويات

- `SKILL.md` — سكل التصميم (يوضع في `~/.claude/skills/almuthanna-designer/`)
- `المثنى — الهوية البصرية.md` — دليل الهوية البصرية الشامل (يوضع في `~/Desktop/`)

## التثبيت

```bash
# 1. انسخ السكل
mkdir -p ~/.claude/skills/almuthanna-designer
cp SKILL.md ~/.claude/skills/almuthanna-designer/

# 2. انسخ دليل الهوية
cp "المثنى — الهوية البصرية.md" ~/Desktop/

# 3. أنشئ مجلدات العمل
mkdir -p ~/Desktop/design-drafts ~/Desktop/design-final
```

## الاستخدام

داخل Claude Code:
```
/design صمم لي بوست عن أهمية البراندنق
```

## المميزات

- 20 أسلوب تصميم جاهز
- جميع مقاسات LinkedIn 2026
- نظام خطوط كامل (IBM Plex Sans Arabic)
- قواعد RTL عربي
- Dark Mode متوافق
- سير عمل: HTML → Playwright → PNG → موافقة
