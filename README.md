# Should-I-Go-Ride-My-Dirt-Bike

A totally random* answer machine for the most important question in life.

\* Always YES!

## Publish on Vercel

1. Push this repo to GitHub (see below).
2. Go to [vercel.com/new](https://vercel.com/new).
3. **Import** your GitHub repository.
4. Leave build settings as default (static site, no build command).
5. Click **Deploy**.

Vercel will redeploy automatically on every push to `main`.

### One-time: GitHub

```bash
git remote add origin https://github.com/YOUR_USER/should-i-go-ride-my-dirt-bike.git
git push -u origin main
```

Or use the GitHub CLI:

```bash
gh repo create should-i-go-ride-my-dirt-bike --public --source=. --remote=origin --push
```

## Run locally

```bash
python3 -m http.server 3847
```

Open http://localhost:3847
