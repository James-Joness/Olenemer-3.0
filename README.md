
override fun onLayout(changed: Boolean, l: Int, t: Int, r: Int, b: Int) {
    val w = r - l
    val h = b - t
    val pw = pillW(w)
    val ph = pillH(h)

    for (s in slots) {
        val x: Int
        val y: Int

        if (mode == OverlayMode.LOADING) {
            x = if (s.left) (0.006f * w).toInt()
                else w - (0.006f * w).toInt() - pw

            y = ((0.4065f + 0.0653f * s.index) * h - ph / 2f).toInt()
        } else {
            // Союзники — вплотную к левому краю.
            // Противники — вплотную к правому краю.
            x = if (s.left) 0 else w - pw

            val rowPitch = if (withNick) 0.052f else 0.047f
            y = (0.028f * h + rowPitch * h * s.index).toInt()
        }

        s.root.layout(x, y, x + pw, y + ph)
    }
}
