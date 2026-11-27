# ==========================================
# 隙生·单相机 — 一相一世界，重掷到满意为止
# 用法：python studio.py            → 默认"一·树"
#       python studio.py 4          → 直接进"四·裂"
#       python studio.py 4 --seed 8021  → 复现某张
# ==========================================
import turtle, random, math, time, sys

BG = "#0a0a0a"
COLORS = ["#00e5ff", "#ff00ea", "#ffb300", "#ffffff", "#00ff6a"]
W, H = 1400, 750

def font(sz, st="normal"):
    for fam in ("Songti SC", "SimSun", "Microsoft YaHei", "sans-serif"):
        return (fam, sz, st)

def _rgb(c):
    c = c.lstrip("#"); return tuple(int(c[i:i+2], 16) for i in (0, 2, 4))

def mix(c1, c2, r):
    a, b = _rgb(c1), _rgb(c2)
    return "#%02x%02x%02x" % tuple(int(a[i] + (b[i] - a[i]) * r) for i in range(3))

# ---------- 五相参数（可实时调）----------
P = {
    1: dict(name="一·树", sub="万千可能是趣味，不是风险。",
            seeds=14, len0=70, depth=7, branch=(1, 2, 2, 3), jitter=14, steps=16, shrink=0.74, width=0.7, glow=True),
    2: dict(name="二·光", sub="结果是光。",
            seeds=16, len0=90, depth=7, branch=(2, 2, 3), jitter=8, steps=18, shrink=0.76, width=0.6, glow=True),
    3: dict(name="三·神", sub="光，是极其完美的。",
            seeds=12, len0=80, depth=7, branch=(2,), jitter=4, steps=20, shrink=0.78, width=0.55, glow=True),
    4: dict(name="四·裂", sub="只有加上了不对称的、充满瑕疵的生命摩擦，\n才长出了这人间无比丰盈的万象。",
            seeds=15, len0=75, depth=7, branch=(2, 3), jitter=18, steps=16, shrink=0.73, width=0.7, glow=True),
    5: dict(name="五·趋", sub="设定好20%的引力，加上不可侵犯的边界，\n然后，静静地朝着自己的缺口生长。",
            seeds=18, len0=65, depth=7, branch=(2, 2), jitter=10, steps=18, shrink=0.75, width=0.6, glow=True),
}

def spawn(phase, p, cx, cy):
    """每相的起笔姿态"""
    if phase == 1:
        return [(cx - 140, cy, random.uniform(55, 105)) for _ in range(p["seeds"])]
    if phase in (2, 3):
        return [(cx, cy - 40, random.uniform(35, 145)) for _ in range(p["seeds"])]
    if phase == 4:
        return [(cx, cy + 20, random.uniform(25, 155)) for _ in range(p["seeds"])]
    return [(cx, cy, random.uniform(25, 155)) for _ in range(p["seeds"])]

def line(t, x1, y1, x2, y2, color, width, glow):
    if glow:
        t.penup(); t.goto(x1, y1); t.pendown()
        t.pensize(width * 3.2); t.color(mix(color, BG, 0.78)); t.goto(x2, y2)
    t.penup(); t.goto(x1, y1); t.pendown()
    t.pensize(width); t.color(color); t.goto(x2, y2)

def grow(t, x, y, angle, length, depth, phase, p, gx=0, gy=0, asym=0):
    if depth == 0 or length < 2.5:
        return
    color = random.choice(COLORS)
    width = max(0.4, p["width"] * (0.45 + depth * 0.12))
    step = length / p["steps"]
    for _ in range(p["steps"]):
        nx = x + math.cos(math.radians(angle)) * step
        ny = y + math.sin(math.radians(angle)) * step
        line(t, x, y, nx, ny, color, width, p["glow"])
        x, y = nx, ny
        angle += random.uniform(-p["jitter"], p["jitter"])
        if phase == 4:
            angle += asym * 0.3
        if phase == 5:
            dx, dy = gx - x, gy - y
            if dx or dy:
                angle += math.degrees(math.atan2(dy, dx)) * 0.02
    for i in range(random.choice(p["branch"])):
        if phase == 3:
            a = angle + (34 if i == 0 else -34)
        elif phase == 4:
            a = angle + (random.uniform(20, 50) if i % 2 == 0 else -random.uniform(20, 50))
            if random.random() < 0.14 and depth <= 4:
                a = random.uniform(-125, -55)
        else:
            a = angle + random.uniform(-42, 42)
        grow(t, x, y, a, length * p["shrink"] * random.uniform(0.92, 1.06),
             depth - 1, phase, p, gx, gy, asym)

# ==========================================
class Studio:
    def __init__(self, phase=1, seed=None):
        self.phase = phase
        self.seed = seed or random.randint(1, 99999)
        self.overlay = False
        self.screen = turtle.Screen()
        self.screen.title("隙生·单相机")
        self.screen.bgcolor(BG); self.screen.setup(W, H); self.screen.tracer(0, 0)
        self.t = turtle.Turtle(); self.t.hideturtle(); self.t.speed(0); self.t.penup()
        self.hud = turtle.Turtle(); self.hud.hideturtle(); self.hud.speed(0); self.hud.penup()
        self._bind()
        self.reroll(self.seed)

    # ---- 绘制 ----
    def reroll(self, seed=None):
        self.seed = seed or random.randint(1, 99999)
        random.seed(self.seed)
        if not self.overlay:
            self.screen.clear(); self.screen.bgcolor(BG); self.screen.tracer(0, 0)
            self.t.hideturtle(); self.t.penup()
        self.draw()

    def draw(self):
        p = P[self.phase]; cx, cy = 0, -180
        asym = random.uniform(-18, 18)
        gx, gy = cx, cy - 380
        for (x, y, a) in spawn(self.phase, p, cx, cy):
            grow(self.t, x, y, a, p["len0"], p["depth"], self.phase, p, gx, gy, asym)
        self.screen.update()
        self.hud_draw()

    def hud_draw(self):
        p = P[self.phase]
        self.hud.clear(); self.hud.penup(); self.hud.hideturtle()
        x, y = -W // 2 + 50, H // 2 - 70
        self.hud.goto(x, y); self.hud.color("#ffffff")
        self.hud.write(p["name"], align="left", font=font(24))
        self.hud.goto(x, y - 44); self.hud.color("#888888")
        self.hud.write(p["sub"], align="left", font=font(14))
        self.hud.goto(x, y - 96); self.hud.color("#00e5ff")
        self.hud.write(f"seed {self.seed}", align="left", font=font(16, "bold"))
        self.hud.goto(x, y - 122); self.hud.color("#666666")
        self.hud.write(f"depth {p['depth']}  seeds {p['seeds']}  jitter {p['jitter']}  glow {p['glow']}",
                       align="left", font=font(12))
        self.hud.goto(W // 2 - 50, -H // 2 + 40); self.hud.color("#555555")
        self.hud.write("空格重掷 · 1-5换相 · u/d深度 · i/o密度 · g辉光 · x叠加 · s保存 · q退出",
                       align="right", font=font(12))
        self.screen.update()

    # ---- 交互 ----
    def _bind(self):
        s = self.screen
        s.onkey(lambda: self.reroll(), "space")
        s.onkey(lambda: self.reroll(), "r")
        for i in range(1, 6):
            s.onkey(lambda i=i: self.switch(i), str(i))
        s.onkey(lambda: self.bump("depth", +1), "u")
        s.onkey(lambda: self.bump("depth", -1), "d")
        s.onkey(lambda: self.bump("seeds", +2), "i")
        s.onkey(lambda: self.bump("seeds", -2), "o")
        s.onkey(self.toggle_glow, "g")
        s.onkey(self.toggle_overlay, "x")
        s.onkey(self.save, "s")
        s.onkey(self.quit, "q")
        s.listen()

    def switch(self, i):
        self.phase = i; self.reroll()

    def bump(self, key, delta):
        p = P[self.phase]
        lo, hi = (3, 8) if key == "depth" else (4, 30)
        p[key] = max(lo, min(hi, p[key] + delta))
        self.reroll()

    def toggle_glow(self):
        P[self.phase]["glow"] = not P[self.phase]["glow"]; self.reroll()

    def toggle_overlay(self):
        self.overlay = not self.overlay; self.reroll()

    def save(self):
        try:
            fn = f"xi_{self.phase}_{self.seed}.eps"
            self.screen.getcanvas().postscript(file=fn)
            print(f"已保存：{fn}")
        except Exception as e:
            print("保存失败：", e)

    def quit(self):
        self.screen.bye()

if __name__ == "__main__":
    args = [a for a in sys.argv[1:]]
    ph = int(args[0]) if args and args[0].isdigit() else 1
    sd = None
    if "--seed" in args:
        sd = int(args[args.index("--seed") + 1])
    Studio(ph, sd)
    turtle.done()
