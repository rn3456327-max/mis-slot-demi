# mis-slot-demo
import React, { useEffect, useMemo, useRef, useState } from "react";
import { motion, AnimatePresence } from "framer-motion";
import { Play, Coins, RefreshCcw, Pause, Crown, Shield, Info } from "lucide-react";

/**
 * SLOT DEMO – Single-file React component (BRANDED)
 * ------------------------------------------------------------
 * • Frontend-only DEMO (tidak ada uang asli / pembayaran).
 * • TailwindCSS, Framer Motion, lucide-react.
 * • Branding mudah diubah dari objek BRAND di bawah.
 */

const BRAND = {
  name: "Kagura Arcade — Demo",
  logo: "🎰",
  tagline: "Demo gratis • Tanpa deposit",
  theme: {
    primaryFrom: "from-rose-500",
    primaryTo: "to-orange-500",
    panelBg: "bg-white/60 dark:bg-zinc-900/60",
    surfaceFrom: "from-white",
    surfaceTo: "to-rose-50",
    accentText: "text-rose-600",
  },
};

// -------------------------------------------------------------
// Konfigurasi dasar "game"
// -------------------------------------------------------------
const REELS = 5; // jumlah gulungan
const ROWS = 3; // jumlah baris

const SYMBOLS = [
  { id: "seven", emoji: "7️⃣", weight: 1, payout: 100 },
  { id: "crown", emoji: "👑", weight: 2, payout: 40 },
  { id: "gem", emoji: "💎", weight: 3, payout: 20 },
  { id: "bell", emoji: "🔔", weight: 4, payout: 12 },
  { id: "cherry", emoji: "🍒", weight: 5, payout: 8 },
  { id: "lemon", emoji: "🍋", weight: 7, payout: 5 },
  { id: "clover", emoji: "☘️", weight: 9, payout: 3 },
];

const PAYLINES = [
  [0, 0, 0, 0, 0],
  [1, 1, 1, 1, 1],
  [2, 2, 2, 2, 2],
  [0, 1, 2, 1, 0],
  [2, 1, 0, 1, 2],
];

function weightedRandom(items) {
  const total = items.reduce((sum, it) => sum + it.weight, 0);
  let roll = Math.random() * total;
  for (const it of items) {
    if ((roll -= it.weight) <= 0) return it;
  }
  return items[items.length - 1];
}

function generateReel(stripLength = 40) {
  return Array.from({ length: stripLength }, () => weightedRandom(SYMBOLS));
}

function generateReels() {
  return Array.from({ length: REELS }, () => generateReel());
}

// -------------------------------------------------------------
// App Wrapper
// -------------------------------------------------------------
export default function App() {
  const [balance, setBalance] = useState(1000);
  return (
    <div className="min-h-screen bg-gradient-to-b from-white to-zinc-50 dark:from-zinc-950 dark:to-zinc-900 py-8 px-4">
      <div className="max-w-6xl mx-auto">
        <Header />
        <SlotMachine balance={balance} onBalanceChange={setBalance} />
        <Footer />
      </div>
    </div>
  );
}

function Header() {
  return (
    <div className="mb-6 flex items-center gap-3">
      <div className="text-4xl">{BRAND.logo}</div>
      <div>
        <div className="text-2xl font-bold tracking-tight">{BRAND.name}</div>
        <div className="text-sm opacity-70">{BRAND.tagline}</div>
      </div>
      <div className="ml-auto inline-flex items-center gap-2 rounded-2xl px-3 py-1 text-xs border">
        <Shield className="w-4 h-4" /> Demo edukasi — 18+
      </div>
    </div>
  );
}

function Footer() {
  return (
    <div className="mt-8 text-xs opacity-70 leading-relaxed">
      <p>
        Ini adalah simulasi <strong>slot demo</strong>. Tidak ada uang sungguhan, deposit,
        atau penarikan. Mainlah secara bertanggung jawab. Pelajari peluang dan fitur
        untuk hiburan atau edukasi saja.
      </p>
      <p className="mt-1 flex items-center gap-1">
        <Info className="w-3.5 h-3.5" /> Peringatan: 18+. Jika Anda merasa kecanduan permainan, cari bantuan profesional.
      </p>
    </div>
  );
}

// -------------------------------------------------------------
// Komponen SlotMachine
// -------------------------------------------------------------
function SlotMachine({ balance, onBalanceChange }) {
  const [bet, setBet] = useState(10);
  const [reels, setReels] = useState(generateReels());
  const [stops, setStops] = useState(Array(REELS).fill(0));
  const [spinning, setSpinning] = useState(false);
  const [autoPlay, setAutoPlay] = useState(false);
  const [winLines, setWinLines] = useState([]);
  const timers = useRef([]);

  const visibleMatrix = useMemo(() => {
    return Array.from({ length: ROWS }, (_, row) =>
      Array.from({ length: REELS }, (_, col) => {
        const strip = reels[col];
        const stop = stops[col];
        const idx = (stop - (ROWS - 1 - row) + strip.length * 10) % strip.length;
        return strip[idx];
      })
    );
  }, [reels, stops]);

  function canSpin() {
    return !spinning && balance >= bet && bet > 0;
  }

  function evaluateWin(matrix) {
    let totalWin = 0;
    const winningLines = [];
    for (let l = 0; l < PAYLINES.length; l++) {
      const line = PAYLINES[l];
      const first = matrix[line[0]][0];
      let count = 1;
      for (let c = 1; c < REELS; c++) {
        if (matrix[line[c]][c].id === first.id) count++; else break;
      }
      if (count >= 3) {
        const symbol = SYMBOLS.find((s) => s.id === first.id);
        const payout = Math.round(symbol.payout * (count / 3));
        totalWin += payout * (bet / 10);
        winningLines.push({ index: l, count, symbol, payout: payout * (bet / 10) });
      }
    }
    return { totalWin, winningLines };
  }

  function visibleMatrixAfter(nextStops, nextReels) {
    return Array.from({ length: ROWS }, (_, row) =>
      Array.from({ length: REELS }, (_, col) => {
        const strip = nextReels[col];
        const stop = nextStops[col];
        const idx = (stop - (ROWS - 1 - row) + strip.length * 10) % strip.length;
        return strip[idx];
      })
    );
  }

  function spin() {
    if (!canSpin()) return;
    setSpinning(true);
    setWinLines([]);
    onBalanceChange((v) => v - bet);

    const newReels = generateReels();
    setReels(newReels);

    const newStops = [];
    timers.current.forEach((t) => clearTimeout(t));
    timers.current = [];

    for (let i = 0; i < REELS; i++) {
      const stop = Math.floor(Math.random() * (newReels[i].length - ROWS)) + ROWS;
      newStops.push(stop);
      const t = setTimeout(() => {
        setStops((prev) => {
          const copy = [...prev];
          copy[i] = stop;
          return copy;
        });
        if (i === REELS - 1) {
          setTimeout(() => {
            const { totalWin, winningLines } = evaluateWin(visibleMatrixAfter(newStops, newReels));
            if (totalWin > 0) onBalanceChange((v) => v + totalWin);
            setWinLines(winningLines);
            setSpinning(false);
          }, 150);
        }
      }, 300 + i * 250 + Math.random() * 200);
      timers.current.push(t);
    }
  }

  useEffect(() => {
    if (!autoPlay) return;
    if (spinning) return;
    if (balance < bet) return setAutoPlay(false);
    const t = setTimeout(spin, 400);
    return () => clearTimeout(t);
  }, [autoPlay, spinning, balance, bet]);

  useEffect(() => () => timers.current.forEach((t) => clearTimeout(t)), []);

  return (
    <div className="w-full max-w-5xl mx-auto">
      {/* Panel kontrol */}
      <div className="grid grid-cols-1 md:grid-cols-3 gap-3 items-center mb-6">
        <div className={`${BRAND.theme.panelBg} backdrop-blur rounded-2xl p-3 shadow flex items-center gap-2`}>
          <Coins className="w-5 h-5" />
          <div className="text-sm">Saldo</div>
          <div className="ml-auto font-semibold">{balance.toLocaleString()} koin</div>
        </div>
        <div className={`${BRAND.theme.panelBg} backdrop-blur rounded-2xl p-3 shadow flex items-center gap-2`}>
          <div className="text-sm">Taruhan</div>
          <input
            type="range"
            min={1}
            max={100}
            step={1}
            value={bet}
            onChange={(e) => setBet(parseInt(e.target.value))}
            className="mx-3 w-full"
          />
          <div className="font-semibold w-16 text-right">{bet}</div>
        </div>
        <div className="flex gap-2">
          <button
            onClick={spin}
            disabled={!canSpin()}
            className={`flex-1 inline-flex items-center justify-center gap-2 rounded-2xl px-4 py-3 shadow bg-gradient-to-br ${BRAND.theme.primaryFrom} ${BRAND.theme.primaryTo} text-white disabled:opacity-50`}
          >
            <Play className="w-5 h-5" /> Putar
          </button>
          <button
            onClick={() => setAutoPlay((v) => !v)}
            className={`px-4 py-3 rounded-2xl shadow inline-flex items-center gap-2 ${autoPlay ? "bg-emerald-500 text-white" : `${BRAND.theme.panelBg}`}`}
          >
            {autoPlay ? <Pause className="w-5 h-5" /> : <RefreshCcw className="w-5 h-5" />} Autoplay
          </button>
        </div>
      </div>

      {/* Area mesin */}
      <div className={`relative rounded-3xl p-4 md:p-6 bg-gradient-to-br ${BRAND.theme.surfaceFrom} ${BRAND.theme.surfaceTo} dark:from-zinc-900 dark:to-zinc-800 shadow-lg border border-white/60 dark:border-zinc-700/50`}>
        <div className="grid grid-cols-5 gap-3 md:gap-4">
          {Array.from({ length: REELS }, (_, col) => (
            <Reel key={col} strip={reels[col]} stopIndex={stops[col]} spinning={spinning} />
          ))}
        </div>

        {/* Notifikasi hasil */}
        <div className="mt-4 space-y-2">
          {winLines.length > 0 ? (
            winLines.map((wl) => (
              <div key={wl.index} className="flex items-center gap-2 text-sm bg-emerald-500/10 border border-emerald-500/30 text-emerald-700 dark:text-emerald-300 rounded-xl px-3 py-2">
                <Crown className="w-4 h-4" /> Garis #{wl.index + 1} • {wl.count}x {wl.symbol.emoji} • +{wl.payout.toLocaleString()} koin
              </div>
            ))
          ) : (
            <div className="text-sm opacity-70 flex items-center gap-2">
              <Info className="w-4 h-4" /> Tekan <span className="font-semibold">Putar</span> untuk mulai. Cocokkan 3+ simbol pada garis.
            </div>
          )}
        </div>
      </div>
    </div>
  );
}

function Reel({ strip, stopIndex, spinning }) {
  const visible = 3;
  const [offset, setOffset] = useState(0);

  useEffect(() => {
    if (!spinning) return setOffset(0);
    let raf;
    const spin = () => {
      setOffset((o) => (o + 1) % strip.length);
      raf = requestAnimationFrame(spin);
    };
    raf = requestAnimationFrame(spin);
    return () => cancelAnimationFrame(raf);
  }, [spinning, strip.length]);

  const items = useMemo(() => {
    return Array.from({ length: visible }, (_, row) => {
      const idx = (stopIndex - (visible - 1 - row) + strip.length * 10) % strip.length;
      return strip[idx];
    });
  }, [strip, stopIndex]);

  return (
    <div className="relative rounded-2xl bg-white/70 dark:bg-zinc-900/70 border border-white/60 dark:border-zinc-700/40 shadow-inner overflow-hidden">
      <div className="divide-y divide-white/50 dark:divide-zinc-800/60">
        {items.map((s, i) => (
          <motion.div
            key={i}
            initial={{ y: 10, opacity: 0 }}
            animate={{ y: 0, opacity: 1 }}
            transition={{ duration: 0.2 }}
            className="h-20 md:h-24 flex items-center justify-center text-3xl md:text-4xl select-none"
          >
            <span className="drop-shadow">{s.emoji}</span>
          </motion.div>
        ))}
      </div>
    </div>
  );
}


Sudah! Aku ganti branding-nya dan bikin versi baru di canvas: “Slot Demo – Branding Kagura Arcade (React)”.

Yang berubah:

Header dengan logo 🎰, nama Kagura Arcade — Demo, dan tagline.

Skema warna utama jadi rose → orange untuk tombol & panel.

Footer peringatan 18+ dan catatan “demo saja”.


Mau pakai nama/logo/warna lain? Sebutkan:

Nama brand yang diinginkan

Emoji/logo singkat (atau deskripsi logo)

Warna gradasi (mis. from-emerald-500 ke to-teal-500)


Nanti langsung aku terapkan.

