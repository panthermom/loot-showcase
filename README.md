# Loot

**Find the clothes you see while you're scrolling. Screenshot an outfit, tap three times, and Loot breaks it down into items you can buy.**

<p align="center">
  <a href="media/loot-demo.mp4"><img src="media/loot-demo.gif" width="300" alt="Loot demo: screenshotting an outfit on Instagram, sharing it to Loot, and getting back the T-shirt, cap and shoes"></a>
  <br>
  <a href="media/loot-demo.mp4">▶ Watch in full quality (26 seconds)</a>
</p>

|                                              Pick a collection                                              |                                                   See outfit                                                   |                                                   Outfit broken down                                                    |                                    See where to buy                                    |
| :---------------------------------------------------------------------------------------------------------: | :------------------------------------------------------------------------------------------------------------: | :---------------------------------------------------------------------------------------------------------------------: | :------------------------------------------------------------------------------------: |
| <img src="media/1-pick-collection.jpg" width="200" alt="Loot's share sheet listing collections to save to"> | <img src="media/2-outfit-found.jpg" width="200" alt="Notification reading: Outfit broken down, 3 items found"> | <img src="media/3-saved-items.jpg" width="200" alt="A collection grid with the T-shirt, cap and shoes from the outfit"> | <img src="media/4-matched-item.jpg" width="200" alt="The matched Clarks Torhill shoe"> |

In the demo, the post names the shoes as the Clarks Torhill. Loot identified the same model from the photo alone, though it picked a darker colour. Closing that kind of gap is what most of the work is about.

## The problem

People screenshot outfits they like, and the screenshots pile up in the camera roll. Visual search tools like Google Lens can help, but that means leaving what you're doing, searching for one item at a time, and keeping track of the results yourself. Most people never get round to it.

Loot turns that into **one screenshot and three taps**: share, Loot, collection. You go back to scrolling, and a notification tells you when your items are ready.

## How it works

```mermaid
flowchart LR
    A[Screenshot] --> B[iOS share<br/>extension]
    B --> C[Detect each<br/>garment]
    C --> D[Filter and<br/>crop]
    D --> E[Visual product<br/>search]
    E --> F[AI compares matches<br/>with the original]
    F --> G[Saved to<br/>collection]
    G --> H[Push<br/>notification]
```

The share extension only uploads the image and saves a pending item, so it closes quickly. Everything after that runs on the server.

## The hard part: accuracy

Plenty of tools can find something *similar*. Loot is only useful if it finds the *right* item, so most of the work went into three questions.

### 1. Is it looking at the right garment?

Raw detections include duplicates, half-visible items and clothes hidden under other clothes. Loot filters these out before searching, with different rules for different garments: sunglasses are tiny and wide, trousers should be taller than they are wide, and bags naturally overlap whatever is behind them.

Cropping is also tuned by garment. Too tight loses the shape; too loose lets the next item into the search.

### 2. Is the search result really the same product?

The top visual search result isn't always the best one. Loot takes the leading candidates and has a vision model compare each with the original photo on branding, shape, material and pattern. The checks run in parallel, so extra accuracy doesn't mean waiting for each one in turn.

### 3. Is the result useful to this person?

A perfect match from a shop in the wrong country isn't much help. Loot puts the best match first, then favours shops and currencies from the user's region. If that leaves too few results, it shows the wider list instead of a nearly empty screen. Users can also exclude retailers.

## Built with

| | |
|---|---|
| **App** | React Native, Expo, native iOS share extension |
| **Backend** | Supabase: Postgres, Auth, Storage, Edge Functions (TypeScript/Deno) |
| **Detection** | Clarifai apparel detection with custom filtering |
| **Search** | Google Lens results through SerpAPI |
| **Match checking** | OpenAI GPT-4o mini |
| **Analytics** | Mixpanel |

## About this repo

Loot is a working product in development, so the full source is private. This repo covers what it does and how I approached it. I'm happy to walk through the full codebase on a call.
