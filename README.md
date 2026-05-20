# Should-I-Go-Ride-My-Dirt-Bike

A totally random* answer machine for the most important question in life.

\* Always YES!

## Publish (GitHub + Vercel)

Git is ready on `main`. Remote:

`https://github.com/Bennidotcom/should-i-go-ride-my-dirt-bike.git`

### 1. Create the GitHub repo

[Create a new public repo](https://github.com/new?name=should-i-go-ride-my-dirt-bike) named **should-i-go-ride-my-dirt-bike** under **Bennidotcom**.

Leave it **empty** (no README, no .gitignore).

### 2. Push

```bash
cd /Users/benjaminjafet/.cursor/projects/empty-window/should-i-go-ride-my-dirt-bike
git push -u origin main
```

### 3. Deploy on Vercel

1. Open [vercel.com/new](https://vercel.com/new).
2. **Import** `Bennidotcom/should-i-go-ride-my-dirt-bike`.
3. Confirm settings (no framework, no build command, output = project root).
4. Click **Deploy**.

Every push to `main` redeploys automatically.

## Run locally

```bash
python3 -m http.server 3847
```

Open http://localhost:3847
