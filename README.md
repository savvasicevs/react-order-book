# React order book component

An order book for stock and FX exchanges and brokerage front ends, in React and Tailwind: bids and asks with depth bars, price grouping, and the cumulative size and value up to any level you point at. MIT, TypeScript, no chart library.

<img src="images/order-book.png" width="392" alt="React order book component: bids and asks for a stock with depth bars">

**Live demo:** https://ssych.com/library/order-book

## Install

With the shadcn CLI, into any React project that uses Tailwind:

```bash
npx shadcn@latest add @ssych/order-book
```

The source lands in your project and is yours to change.

### Copy by hand

1. Copy these files into your project:

   - `components/ui/order-book.tsx`
   - `components/ui/live-figure.tsx`
   - `components/ui/use-pointed.ts`
   - `components/ui/segmented-control.tsx`
   - `components/ui/control-classes.ts`
   - `lib/utils.ts`

2. Install `clsx`, `motion`, `tailwind-merge`.

3. Add the up and down colours to your CSS, next to your shadcn theme. The CLI does this for you; without them the colours are missing.

```css
:root {
  --chart-up: #0e9f61;
  --chart-down: #e0245e;
}

.dark {
  --chart-up: #34c28a;
  --chart-down: #e06a6a;
}
```

## Use

```tsx
import { OrderBook } from "@/components/ui/order-book"

export default function Market() {
  return (
    <OrderBook
      symbol="NVDA"
      unit="shares"
      bids={[{ price: 182.44, size: 1330 }, { price: 182.43, size: 1770 }]}
      asks={[{ price: 182.46, size: 1388 }, { price: 182.48, size: 128 }]}
      tick={0.01}
      groupings={[0.01, 0.05, 0.1]}
      priceDp={2}
      sizeDp={0}
      feed={false}
    />
  )
}
```

Props: symbol, unit, bids, asks (arrays of { price, size }), tick, groupings, rows, priceDp, sizeDp, feed (a demo feed, on by default: turn it off when you pass live levels), className.

## Related components

It is part of [ssych ui](https://ssych.com/library), free MIT components for trading and finance screens: depth-chart, trade-tape, order-ticket, volume-profile, fills-blotter. See them together at https://ssych.com/library/s/order-book.

## License

MIT
