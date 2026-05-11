# gungun.github.com
import { motion } from 'framer-motion'; import { Heart, Sparkles, Stars } from 'lucide-react';

export default function GiftWebsite() { return ( <div className="min-h-screen overflow-hidden bg-gradient-to-br from-pink-100 via-rose-50 to-purple-100 relative flex items-center justify-center px-4 py-10"> <div className="absolute top-0 left-0 w-72 h-72 bg-pink-300 opacity-30 rounded-full blur-3xl"></div> <div className="absolute bottom-0 right-0 w-80 h-80 bg-purple-300 opacity-30 rounded-full blur-3xl"></div>

<motion.div
    animate={{ y: [0, -20, 0] }}
    transition={{ repeat: Infinity, duration: 3 }}
    className="absolute top-10 left-10 text-pink-500"
  >
    <Heart size={42} fill="currentColor" />
  </motion.div>

  <motion.div
    animate={{ y: [0, -15, 0] }}
    transition={{ repeat: Infinity, duration: 4 }}
    className="absolute bottom-10 right-10 text-rose-500"
  >
    <Sparkles size={42} />
  </motion.div>

  <motion.div
    initial={{ opacity: 0, scale: 0.9 }}
    animate={{ opacity: 1, scale: 1 }}
    transition={{ duration: 1 }}
    className="max-w-5xl w-full bg-white/70 backdrop-blur-xl rounded-[40px] overflow-hidden border border-white/40 shadow-[0_10px_60px_rgba(255,105,180,0.25)] relative z-10"
  >
    <div className="relative h-[320px] md:h-[450px] overflow-hidden">
      <img
        src="https://images.unsplash.com/photo-1518199266791-5375a83190b7?q=80&w=1400&auto=format&fit=crop"
        alt="memory"
        className="w-full h-full object-cover hover:scale-110 transition duration-700"
      />

      <div className="absolute inset-0 bg-gradient-to-t from-black/70 via-black/20 to-transparent"></div>

      <motion.img
        initial={{ y: 40, opacity: 0 }}
        animate={{ y: 0, opacity: 1 }}
        transition={{ delay: 0.5, duration: 1 }}
        src="https://cdn-icons-png.flaticon.com/512/2589/2589175.png"
        alt="cute cartoon"
        className="absolute bottom-0 left-1/2 -translate-x-1/2 w-44 md:w-56 drop-shadow-2xl"
      />
    </div>

    <div className="px-6 md:px-16 py-12 text-center">
      <motion.div
        initial={{ opacity: 0, y: 20 }}
        animate={{ opacity: 1, y: 0 }}
        transition={{ delay: 0.8 }}
      >
        <div className="flex justify-center mb-4 text-pink-500">
          <Stars size={38} />
        </div>

        <h1 className="text-5xl md:text-7xl font-black leading-tight bg-gradient-to-r from-pink-500 via-rose-500 to-purple-500 bg-clip-text text-transparent mb-6">
          You Are My
          <br />
          Perfect Match 💞
        </h1>

        <p className="text-lg md:text-2xl text-gray-700 max-w-3xl mx-auto leading-relaxed font-medium">
          In a world full of ordinary moments,
          <span className="text-pink-500 font-bold"> you became my favorite one.</span>
        </p>
      </motion.div>

      <div className="mt-12 grid gap-5">
        {[
          '🌸 Your smile feels like peace.',
          '✨ Every conversation with you feels magical.',
          '💖 This little website was made only for you.',
        ].map((text, i) => (
          <motion.div
            key={i}
            initial={{ opacity: 0, x: -20 }}
            animate={{ opacity: 1, x: 0 }}
            transition={{ delay: 1 + i * 0.2 }}
            className="bg-white/80 border border-pink-100 rounded-3xl p-5 shadow-lg text-lg md:text-xl text-gray-700 font-medium hover:scale-[1.02] transition"
          >
            {text}
          </motion.div>
        ))}
      </div>

      <motion.div
        animate={{ scale: [1, 1.08, 1] }}
        transition={{ repeat: Infinity, duration: 2 }}
        className="flex justify-center gap-6 text-5xl mt-12"
      >
        <span>🐻</span>
        <span>💖</span>
        <span>🐰</span>
      </motion.div>

      <motion.button
        whileHover={{ scale: 1.08 }}
        whileTap={{ scale: 0.95 }}
        className="mt-12 bg-gradient-to-r from-pink-500 to-rose-500 text-white px-10 py-4 rounded-full text-xl font-semibold shadow-2xl"
      >
        Forever Starts Here 💌
      </motion.button>

      <div className="mt-12 text-gray-500 italic text-sm md:text-base">
        Made specially with love by [YOUR NAME] ✨
      </div>
    </div>
  </motion.div>
</div>

); }
