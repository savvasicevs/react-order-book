# React order book component

An order book for stock and FX exchanges and brokerage front ends, in React and Tailwind: bids and asks with depth bars, price grouping, and the cumulative size and value up to any level you point at. MIT, TypeScript, no chart library.

![React order book component](images/06-order-book.png)

**Live demo:** https://ssych.com/library/order-book

## Install

With the shadcn CLI, into any React project that uses Tailwind:

```bash
npx shadcn@latest add @ssych/order-book
```

The source lands in your project and is yours to change. Or copy the files by hand:

- `components/ui/order-book.tsx`
- `components/ui/live-figure.tsx`
- `components/ui/use-pointed.ts`
- `components/ui/segmented-control.tsx`
- `components/ui/control-classes.ts`
- `lib/utils.ts`

and install `clsx`, `motion`, `tailwind-merge`.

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

It is part of [ssych ui](https://ssych.com/library), free MIT components for trading and finance screens: depth-chart, trade-tape, order-ticket, positions-table, fills-blotter. See them together at https://ssych.com/library/s/order-book.

## License

MIT
