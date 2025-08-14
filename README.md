import React from "react";
import { motion } from "framer-motion";
import { Music, Play, Mail, Instagram, Youtube, Globe, ExternalLink, ChevronRight, Phone, MapPin, Twitter, Facebook, Disc3, Users, Sparkles, Download, ChevronDown } from "lucide-react";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Textarea } from "@/components/ui/textarea";
import { Badge } from "@/components/ui/badge";
import { TooltipProvider } from "@/components/ui/tooltip";
import { ResponsiveContainer, LineChart, Line, XAxis, YAxis, Tooltip as RechartTooltip } from "recharts";

const LABEL = {
  name: "Bigpapamadethis",
  tagline: "Beats. Belief. Big Energy.",
  location: "Nairobi, Kenya",
  email: "contact@bigpapamadethis.com",
  phone: "+254 700 000 000",
  socials: {
    instagram: "https://www.instagram.com/bigpapamadethis/?hl=en",
    facebook: "https://www.facebook.com/p/Bigpapa-MADE-This-100064254602338/",
    x: "https://x.com/FREEFIREBEATS/status/1715462506376819083",
    youtube: "https://youtube.com/",
    website: "https://example.com",
  },
};

// ...rest of the code remains unchanged, except in Hero's social links section:
// Replace social link rendering with updated links and Facebook icon.

function Hero() {
  return (
    <section className="relative isolate pt-16 sm:pt-24 lg:pt-28">
      <div className="absolute inset-0 -z-10 bg-[radial-gradient(80%_60%_at_50%_-10%,rgba(56,189,248,0.25),transparent)]" />
      <div className="grid items-center gap-10 md:grid-cols-2">
        <motion.div variants={fade} initial="hidden" whileInView="show" viewport={{ once: true }}>
          <h1 className="text-4xl sm:text-5xl lg:text-6xl font-black tracking-tight leading-tight">
            {LABEL.name}
          </h1>
          <p className="mt-4 text-lg text-slate-300 max-w-prose">
            {LABEL.tagline} — an independent music label and production house based in {LABEL.location}.
          </p>
          <div className="mt-6 flex flex-wrap items-center gap-3">
            <Button className="rounded-2xl" size="lg">
              Stream Latest <ChevronRight className="ml-2 h-5 w-5" />
            </Button>
            <Button className="rounded-2xl" variant="secondary" size="lg">
              Book Studio <Mail className="ml-2 h-5 w-5" />
            </Button>
          </div>
          <div className="mt-4 flex gap-3 text-slate-300">
            <SmallLink href={LABEL.socials.instagram} icon={<Instagram className="h-4 w-4" />} label="Instagram" />
            <SmallLink href={LABEL.socials.facebook} icon={<Facebook className="h-4 w-4" />} label="Facebook" />
            <SmallLink href={LABEL.socials.youtube} icon={<Youtube className="h-4 w-4" />} label="YouTube" />
            <SmallLink href={LABEL.socials.x} icon={<Twitter className="h-4 w-4" />} label="X" />
            <SmallLink href={LABEL.socials.website} icon={<Globe className="h-4 w-4" />} label="Website" />
          </div>
        </motion.div>
        {/* Remainder of Hero unchanged */}
      </div>
    </section>
  );
}

// Other sections remain unchanged
