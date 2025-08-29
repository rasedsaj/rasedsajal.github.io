import React, { useMemo, useRef, useState, useEffect } from "react";
import { motion } from "framer-motion";
import { 
  Github, Linkedin, Mail, Twitter, 
  ArrowRight, Sparkles, Sun, Moon, 
  Code2, Database, PenTool, Blocks, GraduationCap, 
  ChevronDown
} from "lucide-react";

// shadcn/ui components
import { Button } from "@/components/ui/button";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";
import { Input } from "@/components/ui/input";
import { Textarea } from "@/components/ui/textarea";
import { Tooltip, TooltipContent, TooltipProvider, TooltipTrigger } from "@/components/ui/tooltip";
import { Switch } from "@/components/ui/switch";

// ---------- Utility ----------
const sectionIds = ["home", "about", "projects", "skills", "contact"] as const;

type SectionId = typeof sectionIds[number];

const useTheme = () => {
  const [dark, setDark] = useState<boolean>(() => {
    if (typeof window === "undefined") return true;
    const saved = window.localStorage.getItem("portfolio-theme");
    return saved ? saved === "dark" : true;
  });
  useEffect(() => {
    try {
      window.localStorage.setItem("portfolio-theme", dark ? "dark" : "light");
    } catch {}
  }, [dark]);
  return { dark, setDark };
};

const scrollTo = (id: SectionId) => {
  const el = document.getElementById(id);
  if (el) el.scrollIntoView({ behavior: "smooth", block: "start" });
};

// Animated gradient background with soft particles
const AnimatedBackdrop: React.FC = () => {
  return (
    <div className="pointer-events-none absolute inset-0 overflow-hidden">
      {/* gradient */}
      <div className="absolute inset-0 bg-gradient-to-br from-indigo-500/20 via-fuchsia-500/10 to-cyan-500/20 dark:from-indigo-400/10 dark:via-fuchsia-400/10 dark:to-cyan-400/10" />
      {/* blobs */}
      <motion.div
        className="absolute -top-24 -left-16 h-72 w-72 rounded-full bg-purple-400/30 blur-3xl dark:bg-purple-500/20"
        animate={{ y: [0, 30, 0], x: [0, 20, 0] }}
        transition={{ duration: 12, repeat: Infinity, ease: "easeInOut" }}
      />
      <motion.div
        className="absolute -bottom-24 -right-16 h-80 w-80 rounded-full bg-cyan-400/30 blur-3xl dark:bg-cyan-500/20"
        animate={{ y: [0, -25, 0], x: [0, -15, 0] }}
        transition={{ duration: 14, repeat: Infinity, ease: "easeInOut" }}
      />
      {/* subtle noise overlay */}
      <div className="absolute inset-0 opacity-[0.06] mix-blend-soft-light" style={{ backgroundImage: "radial-gradient(#ffffff 1px, transparent 1px)", backgroundSize: "20px 20px" }} />
    </div>
  );
};

// ---------- Main Component ----------
export default function Portfolio() {
  const { dark, setDark } = useTheme();
  const [active, setActive] = useState<SectionId>("home");

  // track active section for nav highlighting
  useEffect(() => {
    const obs = new IntersectionObserver(
      (entries) => {
        entries.forEach((entry) => {
          if (entry.isIntersecting) {
            const id = entry.target.id as SectionId;
            setActive(id);
          }
        });
      },
      { rootMargin: "-40% 0px -55% 0px", threshold: [0, 0.2, 0.6, 1] }
    );

    sectionIds.forEach((id) => {
      const node = document.getElementById(id);
      if (node) obs.observe(node);
    });
    return () => obs.disconnect();
  }, []);

  // demo projects
  const projects = useMemo(
    () => [
      {
        title: "Nova UI Kit",
        image: "https://images.unsplash.com/photo-1541560052-77ec1bbc09f7?q=80&w=1200&auto=format&fit=crop",
        desc: "A minimalist component library for fast prototyping.",
        link: "#",
      },
      {
        title: "Aether Analytics",
        image: "https://images.unsplash.com/photo-1551281044-8d8d0d8d8d8d?q=80&w=1200&auto=format&fit=crop",
        desc: "Lightweight dashboards with delightful micro‑interactions.",
        link: "#",
      },
      {
        title: "Orbit Portfolio",
        image: "https://images.unsplash.com/photo-1518779578993-ec3579fee39f?q=80&w=1200&auto=format&fit=crop",
        desc: "A blazing‑fast personal site built with React and Tailwind.",
        link: "#",
      },
      {
        title: "Pulse CMS",
        image: "https://images.unsplash.com/photo-1550439062-609e1531270e?q=80&w=1200&auto=format&fit=crop",
        desc: "Markdown‑first content engine with instant preview.",
        link: "#",
      },
    ],
    []
  );

  const skills = [
    { name: "React", icon: <Code2 className="h-5 w-5" />, level: 90 },
    { name: "TypeScript", icon: <Code2 className="h-5 w-5" />, level: 85 },
    { name: "TailwindCSS", icon: <Blocks className="h-5 w-5" />, level: 92 },
    { name: "Node.js", icon: <Database className="h-5 w-5" />, level: 80 },
    { name: "UI/UX", icon: <PenTool className="h-5 w-5" />, level: 82 },
    { name: "Framer Motion", icon: <Sparkles className="h-5 w-5" />, level: 78 },
  ];

  return (
    <TooltipProvider>
      <div className={"min-h-screen w-full " + (dark ? "dark" : "") }>
        <div className="relative bg-white text-slate-800 transition-colors duration-300 dark:bg-slate-950 dark:text-slate-100">
          <AnimatedBackdrop />

          {/* ----- Navbar ----- */}
          <header className="sticky top-0 z-50 backdrop-blur supports-[backdrop-filter]:bg-white/40 dark:supports-[backdrop-filter]:bg-slate-900/40">
            <nav className="mx-auto flex max-w-6xl items-center justify-between px-4 py-3">
              <div className="flex items-center gap-2">
                <div className="h-8 w-8 rounded-2xl bg-gradient-to-tr from-indigo-500 to-fuchsia-500" />
                <span className="font-semibold tracking-tight">YourName</span>
              </div>

              <div className="hidden items-center gap-2 sm:flex">
                {sectionIds.map((id) => (
                  <Button
                    key={id}
                    variant={active === id ? "default" : "ghost"}
                    className="rounded-2xl"
                    onClick={() => scrollTo(id)}
                  >
                    {id.charAt(0).toUpperCase() + id.slice(1)}
                  </Button>
                ))}
                <div className="ml-3 flex items-center gap-2 rounded-2xl bg-white/60 p-2 shadow-sm dark:bg-slate-900/60">
                  <Sun className="h-4 w-4" />
                  <Switch checked={dark} onCheckedChange={setDark} />
                  <Moon className="h-4 w-4" />
                </div>
              </div>

              {/* mobile menu */}
              <div className="flex items-center gap-2 sm:hidden">
                <div className="mr-2 flex items-center gap-2 rounded-2xl bg-white/60 p-2 shadow-sm dark:bg-slate-900/60">
                  <Sun className="h-4 w-4" />
                  <Switch checked={dark} onCheckedChange={setDark} />
                  <Moon className="h-4 w-4" />
                </div>
                <Button variant="default" className="rounded-2xl" onClick={() => scrollTo("contact")}>Hire Me</Button>
              </div>
            </nav>
          </header>

          {/* ----- Hero ----- */}
          <section id="home" className="relative flex min-h-[90vh] items-center">
            <div className="relative mx-auto flex w-full max-w-6xl flex-col items-center px-4 py-24 text-center sm:py-28">
              <motion.h1
                initial={{ opacity: 0, y: 20 }}
                animate={{ opacity: 1, y: 0 }}
                transition={{ duration: 0.6 }}
                className="text-4xl font-extrabold leading-tight tracking-tight sm:text-5xl md:text-6xl"
              >
                Building crisp, modern web experiences
              </motion.h1>
              <motion.p
                initial={{ opacity: 0, y: 20 }}
                animate={{ opacity: 1, y: 0 }}
                transition={{ duration: 0.7, delay: 0.1 }}
                className="mt-4 max-w-2xl text-balance text-base text-slate-600 dark:text-slate-300 sm:text-lg"
              >
                I’m a frontend dev who loves clean design, tiny details, and products that feel alive.
              </motion.p>
              <motion.div
                initial={{ opacity: 0, y: 20 }}
                animate={{ opacity: 1, y: 0 }}
                transition={{ duration: 0.8, delay: 0.2 }}
                className="mt-8 flex flex-wrap items-center justify-center gap-3"
              >
                <Button size="lg" className="rounded-2xl" onClick={() => scrollTo("projects")}>
                  See Projects <ArrowRight className="ml-2 h-4 w-4" />
                </Button>
                <Button size="lg" variant="outline" className="rounded-2xl" onClick={() => scrollTo("contact")}>
                  Contact Me
                </Button>
              </motion.div>

              <motion.div
                initial={{ opacity: 0 }}
                animate={{ opacity: 1 }}
                transition={{ delay: 0.6, duration: 0.8 }}
                className="absolute bottom-6 left-1/2 -translate-x-1/2"
              >
                <ChevronDown className="h-6 w-6 animate-bounce opacity-70" />
              </motion.div>
            </div>
          </section>

          {/* ----- About ----- */}
          <section id="about" className="relative scroll-mt-16">
            <div className="mx-auto max-w-6xl px-4 py-20">
              <div className="grid items-center gap-10 md:grid-cols-2">
                <motion.div
                  initial={{ opacity: 0, x: -20 }}
                  whileInView={{ opacity: 1, x: 0 }}
                  viewport={{ once: true, margin: "-100px" }}
                  transition={{ duration: 0.6 }}
                  className="order-2 md:order-none"
                >
                  <h2 className="text-3xl font-bold tracking-tight sm:text-4xl">About Me</h2>
                  <p className="mt-3 text-slate-600 dark:text-slate-300">
                    I craft interfaces with a balance of aesthetics and performance. Clean layouts, accessible components, and smooth animations are my jam.
                  </p>

                  <div className="mt-6 grid gap-4 sm:grid-cols-2">
                    <Card className="rounded-2xl">
                      <CardHeader>
                        <CardTitle className="text-base">Skills</CardTitle>
                      </CardHeader>
                      <CardContent className="text-sm text-slate-600 dark:text-slate-300">
                        React, TypeScript, TailwindCSS, Node.js, Framer Motion
                      </CardContent>
                    </Card>
                    <Card className="rounded-2xl">
                      <CardHeader>
                        <CardTitle className="text-base">Education</CardTitle>
                      </CardHeader>
                      <CardContent className="text-sm text-slate-600 dark:text-slate-300">
                        B.Sc. in Computer Science — 2024
                      </CardContent>
                    </Card>
                    <Card className="rounded-2xl">
                      <CardHeader>
                        <CardTitle className="text-base">Interests</CardTitle>
                      </CardHeader>
                      <CardContent className="text-sm text-slate-600 dark:text-slate-300">
                        Design systems, motion design, open source
                      </CardContent>
                    </Card>
                    <Card className="rounded-2xl">
                      <CardHeader>
                        <CardTitle className="text-base">Currently</CardTitle>
                      </CardHeader>
                      <CardContent className="text-sm text-slate-600 dark:text-slate-300">
                        Building delightful, fast UIs
                      </CardContent>
                    </Card>
                  </div>
                </motion.div>

                <motion.div
                  initial={{ opacity: 0, x: 20 }}
                  whileInView={{ opacity: 1, x: 0 }}
                  viewport={{ once: true, margin: "-100px" }}
                  transition={{ duration: 0.6 }}
                  className="order-1 md:order-none"
                >
                  <div className="relative mx-auto aspect-square max-w-sm overflow-hidden rounded-2xl shadow-xl">
                    <img
                      src="https://images.unsplash.com/photo-1544723795-3fb6469f5b39?q=80&w=1200&auto=format&fit=crop"
                      alt="Your portrait"
                      className="h-full w-full object-cover"
                    />
                    <div className="pointer-events-none absolute inset-0 bg-gradient-to-t from-black/40 to-transparent" />
                  </div>
                </motion.div>
              </div>
            </div>
          </section>

          {/* ----- Projects ----- */}
          <section id="projects" className="relative scroll-mt-16">
            <div className="mx-auto max-w-6xl px-4 py-20">
              <div className="mb-8 flex items-end justify-between gap-4">
                <div>
                  <h2 className="text-3xl font-bold tracking-tight sm:text-4xl">Projects</h2>
                  <p className="mt-2 text-sm text-slate-600 dark:text-slate-300">A selection of work I’m proud of.</p>
                </div>
                <Button variant="outline" className="rounded-2xl" onClick={() => window.open("#", "_blank")}>View All</Button>
              </div>

              <div className="grid gap-6 sm:grid-cols-2 lg:grid-cols-3">
                {projects.map((p, i) => (
                  <motion.div
                    key={i}
                    initial={{ opacity: 0, y: 20 }}
                    whileInView={{ opacity: 1, y: 0 }}
                    viewport={{ once: true, margin: "-100px" }}
                    transition={{ duration: 0.45, delay: i * 0.05 }}
                  >
                    <Card className="group overflow-hidden rounded-2xl">
                      <div className="relative aspect-[16/10] overflow-hidden">
                        <img src={p.image} alt={p.title} className="h-full w-full object-cover transition-transform duration-500 group-hover:scale-105" />
                        <div className="absolute inset-0 bg-gradient-to-t from-black/50 to-transparent opacity-0 transition-opacity duration-300 group-hover:opacity-100" />
                      </div>
                      <CardHeader>
                        <CardTitle className="flex items-center justify-between text-lg">
                          {p.title}
                          <Tooltip>
                            <TooltipTrigger asChild>
                              <Sparkles className="h-5 w-5 opacity-70" />
                            </TooltipTrigger>
                            <TooltipContent className="rounded-xl">Made with love & TypeScript</TooltipContent>
                          </Tooltip>
                        </CardTitle>
                      </CardHeader>
                      <CardContent>
                        <p className="text-sm text-slate-600 dark:text-slate-300">{p.desc}</p>
                        <div className="mt-4">
                          <Button className="rounded-2xl" onClick={() => window.open(p.link, "_blank")}>View Project</Button>
                        </div>
                      </CardContent>
                    </Card>
                  </motion.div>
                ))}
              </div>
            </div>
          </section>

          {/* ----- Skills ----- */}
          <section id="skills" className="relative scroll-mt-16">
            <div className="mx-auto max-w-6xl px-4 py-20">
              <h2 className="text-3xl font-bold tracking-tight sm:text-4xl">Skills</h2>
              <p className="mt-2 text-sm text-slate-600 dark:text-slate-300">Hover to see details. Bars animate into view.</p>

              <div className="mt-8 grid gap-5 sm:grid-cols-2">
                {skills.map((s, i) => (
                  <Card key={s.name} className="rounded-2xl p-4">
                    <div className="flex items-center justify-between">
                      <div className="flex items-center gap-2">
                        {s.icon}
                        <span className="font-medium">{s.name}</span>
                      </div>
                      <span className="text-sm opacity-70">{s.level}%</span>
                    </div>
                    <Tooltip>
                      <TooltipTrigger asChild>
                        <div className="mt-3 h-2 w-full rounded-full bg-slate-200 dark:bg-slate-800">
                          <motion.div
                            initial={{ width: 0 }}
                            whileInView={{ width: `${s.level}%` }}
                            viewport={{ once: true, margin: "-80px" }}
                            transition={{ duration: 1, ease: "easeOut" }}
                            className="h-2 rounded-full bg-gradient-to-r from-indigo-500 via-fuchsia-500 to-cyan-500"
                          />
                        </div>
                      </TooltipTrigger>
                      <TooltipContent className="rounded-xl">Experience level: {s.level}%</TooltipContent>
                    </Tooltip>
                  </Card>
                ))}
              </div>
            </div>
          </section>

          {/* ----- Contact ----- */}
          <section id="contact" className="relative scroll-mt-16">
            <div className="mx-auto max-w-6xl px-4 py-20">
              <div className="grid gap-8 md:grid-cols-2">
                <div>
                  <h2 className="text-3xl font-bold tracking-tight sm:text-4xl">Let’s talk</h2>
                  <p className="mt-2 text-slate-600 dark:text-slate-300">Have an idea, project, or role in mind? Drop a message—I’ll reply soon.</p>

                  <div className="mt-6 flex items-center gap-3">
                    <Button variant="outline" className="rounded-2xl" onClick={() => window.open("mailto:hello@example.com")}> <Mail className="mr-2 h-4 w-4" /> Email </Button>
                    <Button variant="ghost" className="rounded-2xl" onClick={() => window.open("https://github.com", "_blank")}> <Github className="mr-2 h-4 w-4" /> GitHub </Button>
                    <Button variant="ghost" className="rounded-2xl" onClick={() => window.open("https://linkedin.com", "_blank")}> <Linkedin className="mr-2 h-4 w-4" /> LinkedIn </Button>
                    <Button variant="ghost" className="rounded-2xl" onClick={() => window.open("https://twitter.com", "_blank")}> <Twitter className="mr-2 h-4 w-4" /> Twitter </Button>
                  </div>

                  <div className="mt-8 grid gap-4 sm:grid-cols-2">
                    <Card className="rounded-2xl">
                      <CardHeader className="pb-2">
                        <CardTitle className="flex items-center gap-2 text-base"><GraduationCap className="h-4 w-4"/>Currently Open To</CardTitle>
                      </CardHeader>
                      <CardContent className="text-sm text-slate-600 dark:text-slate-300">Frontend roles, freelance projects</CardContent>
                    </Card>
                    <Card className="rounded-2xl">
                      <CardHeader className="pb-2">
                        <CardTitle className="flex items-center gap-2 text-base"><Sparkles className="h-4 w-4"/>Stack</CardTitle>
                      </CardHeader>
                      <CardContent className="text-sm text-slate-600 dark:text-slate-300">React, TS, Tailwind, Node</CardContent>
                    </Card>
                  </div>
                </div>

                <Card className="rounded-2xl p-6">
                  <form className="space-y-4" onSubmit={(e) => { e.preventDefault(); alert("Thanks! I’ll get back to you."); }}>
                    <div>
                      <label className="mb-1 block text-sm font-medium">Name</label>
                      <Input required placeholder="Your name" className="rounded-2xl" />
                    </div>
                    <div>
                      <label className="mb-1 block text-sm font-medium">Email</label>
                      <Input required type="email" placeholder="you@example.com" className="rounded-2xl" />
                    </div>
                    <div>
                      <label className="mb-1 block text-sm font-medium">Message</label>
                      <Textarea required placeholder="Say hello…" className="min-h-[120px] rounded-2xl" />
                    </div>
                    <Button type="submit" className="w-full rounded-2xl">Send Message</Button>
                  </form>
                </Card>
              </div>
            </div>
          </section>

          {/* ----- Footer ----- */}
          <footer className="border-t border-slate-200/60 bg-white/60 py-8 text-sm dark:border-slate-800 dark:bg-slate-950/60">
            <div className="mx-auto flex max-w-6xl flex-col items-center justify-between gap-3 px-4 sm:flex-row">
              <p className="opacity-70">© {new Date().getFullYear()} YourName. All rights reserved.</p>
              <div className="flex flex-wrap items-center gap-3">
                {sectionIds.map((id) => (
                  <button
                    key={id}
                    onClick={() => scrollTo(id)}
                    className="rounded-xl px-3 py-1 opacity-80 transition hover:opacity-100"
                  >
                    {id.charAt(0).toUpperCase() + id.slice(1)}
                  </button>
                ))}
              </div>
            </div>
          </footer>
        </div>
      </div>
    </TooltipProvider>
  );
}
