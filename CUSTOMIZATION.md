# 🎨 Customization Guide

Want to personalize your proposal? Here's how!

## 📝 Change the Letter Text

1. Open `index.html` in any text editor (Notepad, VS Code, etc.)
2. Find this section (around line 400-420):

```html
<div class="letter-content">
  <p>You light up my world in ways I never knew possible. 🌟</p>
  
  <p>Every smile, every laugh, every moment with you is a treasure I hold close to my heart. 💖</p>
  
  <p>This Valentine's Day and every day after, I want you to know how incredibly special you are to me.</p>
</div>
```

3. Replace the text with your own words
4. Keep it short and sweet (3 paragraphs recommended)
5. Save the file

## 🎵 Change the Sound Effects

Find these lines (around line 530):
```html
<audio id="hoverSound" src="YOUR_SOUND_URL"></audio>
<audio id="yesSound" src="YOUR_SOUND_URL"></audio>
```

Replace with your own sound URLs!

## 🎨 Change Colors

### Background Gradient
Find (around line 20):
```css
background: linear-gradient(-45deg, #ff9a9e, #fad0c4, #fbc2eb, #a18cd1);
```
Change the hex colors!

### Letter Screen Background
Find (around line 220):
```css
background: linear-gradient(-45deg, #ffb3d9, #ffc0cb, #ffb6c1, #ff69b4);
```

## 😊 Change Teasing Messages

Find (around line 550):
```javascript
const teaseMessages = [
  "Wait, think again! 🥺",
  "Are you sure about that? 💔",
  // Add your own messages here!
];
```

## 🌹 Change Emojis

You can replace:
- 🐱 with 💕 or any emoji you like
- 🌺 with 🌹 or 🌷
- 💋 with ❤️ or 💖

## 💡 Pro Tips

- Keep the letter under 100 words for best impact
- Test on your phone before sending
- Make sure all changes are saved!
- Preview by opening index.html in browser

Happy customizing! 💖
