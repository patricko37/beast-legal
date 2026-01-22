# GitHub Pages Setup for Beast AI Legal Documents

## Quick Setup

### 1. Create a New GitHub Repository

1. Go to https://github.com/new
2. Name it: `beast-legal`
3. Make it **Public** (required for free GitHub Pages)
4. Click "Create repository"

### 2. Upload These Files

Upload all files from this `legal` folder to the repository:
- `index.html`
- `privacy.md`
- `terms.md`
- `support.md`
- `_config.yml`

You can drag and drop files directly in GitHub or use git:

```bash
cd /path/to/beast-legal
git init
git add .
git commit -m "Initial legal pages"
git remote add origin https://github.com/YOUR_USERNAME/beast-legal.git
git push -u origin main
```

### 3. Enable GitHub Pages

1. Go to your repository Settings
2. Scroll to "Pages" in the sidebar
3. Under "Source", select "Deploy from a branch"
4. Select branch: `main`, folder: `/ (root)`
5. Click "Save"

### 4. Wait for Deployment

GitHub Pages takes 1-5 minutes to deploy. Check the "Actions" tab for build status.

### 5. Get Your URLs

Your legal pages will be available at:
- **Privacy Policy:** `https://YOUR_USERNAME.github.io/beast-legal/privacy`
- **Terms of Service:** `https://YOUR_USERNAME.github.io/beast-legal/terms`
- **Support:** `https://YOUR_USERNAME.github.io/beast-legal/support`

### 6. Update the Documents

Before publishing, replace these placeholders in `privacy.md`, `terms.md`, and `support.md`:
- `[YOUR_SUPPORT_EMAIL]` - Your support email address
- `[YOUR_GITHUB_USERNAME]` - Your GitHub username
- `[YOUR_STATE/COUNTRY]` - Your legal jurisdiction (in terms.md)

### 7. Update App Store Connect

Use these URLs in App Store Connect:
- Privacy Policy URL
- Terms of Service URL (optional)
- Support URL

## Customization

### Change Styling
Edit `index.html` to customize the landing page appearance.

### Use a Custom Domain (Optional)
1. Add a `CNAME` file with your domain name
2. Configure DNS to point to GitHub Pages
3. Enable HTTPS in repository Settings > Pages

## Troubleshooting

### Pages not showing?
- Check the Actions tab for build errors
- Ensure the repository is public
- Wait 5 minutes after enabling Pages

### Markdown not rendering?
- GitHub Pages uses Jekyll by default
- Make sure `_config.yml` is present
- Check file extensions are `.md`

### 404 errors?
- Verify file names match the URLs
- Check that files are in the root directory
- Clear browser cache

## Support

If you need help, check:
- [GitHub Pages Documentation](https://docs.github.com/en/pages)
- [Jekyll Documentation](https://jekyllrb.com/docs/)
