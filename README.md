# Christmas Emoji Challenge

A static, single-page emoji guessing game for a Christmas party.

## Deploy to Vercel
1. Upload this folder to a GitHub repository.
2. In Vercel, choose **Add New → Project** and import the repository.
3. Leave Framework Preset as **Other**.
4. Leave Build Command and Output Directory blank (or use `.` as the output directory).
5. Deploy.

You can also use Vercel CLI from this folder:
```bash
npx vercel
```

## Customize
Edit the `rounds` array near the bottom of `index.html`. Each item has an `emoji` and an `answer`.

Add `?projector` to the deployed URL to hide the rules section for a cleaner projector view.
