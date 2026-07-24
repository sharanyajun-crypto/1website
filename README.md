# 💕 Special Interactive Website

A romantic, interactive photo gallery website that takes your boyfriend through your favorite memories together, ending with a heartfelt question.

## Features

✨ **Beautiful UI** - Modern, animated design with gradient backgrounds
📸 **Photo Gallery** - Click through your photos with captions
💫 **Smooth Animations** - Fade-ins, zoom effects, and transitions
📱 **Fully Responsive** - Works perfectly on mobile, tablet, and desktop
💬 **Final Question** - Ask the big question with Yes/No buttons
🎉 **Custom Responses** - Different messages based on his answer

## How to Use

### 1. **Add Your Photos**

Open `script.js` and replace the `photos` array with your own images:

```javascript
const photos = [
    {
        url: 'https://your-image-url-here.jpg',
        caption: 'Your caption here 💕'
    },
    // Add more photos...
];
```

You can host images on:
- **Imgur** (free, no account needed)
- **Cloudinary** (free tier)
- **GitHub** (upload to repo and use raw link)
- **Drives** (Google Drive, OneDrive - get shareable links)

### 2. **Customize Captions**

Edit the `caption` field for each photo with special messages.

### 3. **Customize the Final Question**

Edit the final question in `index.html`:
```html
<p class="final-question">Will you be mine?</p>
```

You can also change the question in the `respondYes()` and `respondNo()` functions in `script.js`.

### 4. **Deploy (Make it Live)**

Choose one of these free options:

#### Option A: GitHub Pages (Easiest)
1. Go to your repository → **Settings** → **Pages**
2. Under "Build and deployment", select:
   - Source: `Deploy from a branch`
   - Branch: `main` / `root`
3. Save and visit `https://sharanyajun-crypto.github.io/1website/`

#### Option B: Netlify (Also Easy)
1. Visit [netlify.com](https://netlify.com)
2. Click "Add new site" → "Import an existing project"
3. Connect your GitHub repo
4. Deploy!

#### Option C: Vercel
1. Visit [vercel.com](https://vercel.com)
2. Import your GitHub repo
3. Deploy with one click!

### 5. **Send Him the Link!**

Once deployed, share the link with your boyfriend! 💌

## File Structure

```
1website/
├── index.html      # Main website structure
├── styles.css      # Beautiful styling & animations
├── script.js       # Interactivity & logic
└── README.md       # This file
```

## Customization Ideas

- 🎨 Change colors in `styles.css` (look for `#667eea`, `#764ba2`, etc.)
- 🎵 Add background music (requires hosting audio file)
- ✍️ Change button text in `index.html`
- 🎬 Add video clips alongside photos
- 🎁 Add a final "gift" screen with a link to something special

## Need Help?

- Want to add music? I can help integrate audio files
- Want more animations? Check out the keyframes in `styles.css`
- Want to add a timer or countdown? I can add that too!

---

Made with 💕 for the most special person. Good luck! 🍀
