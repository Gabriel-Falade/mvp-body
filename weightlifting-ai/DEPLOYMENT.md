# Deployment Guide - AI Fitness Coach

## 🚀 Deploying to Streamlit Cloud

### 1. Required Files (Already Setup)

Make sure these files are in your repo:
- ✅ `app.py` - Main application
- ✅ `requirements.txt` - Python dependencies
- ✅ `packages.txt` - System dependencies
- ✅ `.streamlit/config.toml` - Streamlit configuration
- ✅ `src/` directory - All source code

### 2. Push to GitHub

```bash
git add .
git commit -m "Fix cloud deployment - remove conflicting dependencies"
git push
```

### 3. Deploy on Streamlit Cloud

1. Go to [share.streamlit.io](https://share.streamlit.io)
2. Click "New app"
3. Select your repository
4. Set main file path: `weightlifting-ai/app.py`
5. Click "Deploy"

### 4. Important Notes

**CAMERA LIMITATIONS:**
- ❌ Live camera does NOT work on Streamlit Cloud (server has no camera)
- ✅ Video upload DOES work perfectly
- 💡 App automatically detects cloud and disables camera mode

**FOR USERS:**
- Record videos on phone/laptop
- Upload to the cloud app
- Get instant analysis and feedback

**FOR DEVELOPMENT:**
- Run locally for live camera: `streamlit run app.py`
- Test cloud features: upload mode works the same locally

## 🐛 Troubleshooting

### OpenCV Import Error

If you see `ImportError` with cv2:
1. Ensure `requirement.txt` (singular) is deleted
2. Only `requirements.txt` (plural) should exist
3. Must use `opencv-python-headless` not `opencv-python`

### Memory Issues

If app crashes due to memory:
1. Use smaller video files (< 50MB)
2. Lower resolution videos work better
3. Streamlit Cloud has 1GB RAM limit

### Reboot App

After fixing issues:
1. Go to app settings
2. Click "Reboot app"
3. Or redeploy from GitHub

## 📊 Performance Optimization

**For Best Cloud Performance:**
- Accept videos up to 30 seconds
- Recommend 720p or lower resolution
- MP4 format is most compatible

## ✅ Deployment Checklist

- [ ] Deleted old `requirement.txt` file
- [ ] Only `requirements.txt` exists
- [ ] Uses `opencv-python-headless`
- [ ] Pushed latest changes to GitHub
- [ ] Rebooted Streamlit Cloud app
- [ ] Tested video upload functionality
- [ ] Verified all 11 exercises work

## 🆘 Still Having Issues?

Check Streamlit Cloud logs:
1. Click "Manage app" (bottom right)
2. View logs for detailed errors
3. Look for package installation errors
