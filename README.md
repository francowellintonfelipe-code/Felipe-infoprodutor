# Felipe-infoprodutor
É um site totalmente interativo para as pessoas que querem o melhor buscam por aumento em seu salário
import { useState } from "react";
import { motion } from "framer-motion";
import { CheckCircle, BookOpen, Rocket, Users, TrendingUp, Globe, Lightbulb } from "lucide-react";
import { Button } from "@/components/ui/button";
import { Card, CardContent } from "@/components/ui/card";

export default function EbookLanding() {
  const chapters = [
    { icon: <BookOpen className="w-6 h-6 text-blue-600" />, title: "Marketing Digital", desc: "Entenda os pilares do marketing digital e por que ele cresce tanto." },
    { icon: <Lightbulb className="w-6 h-6 text-yellow-500" />, title: "Planejamento da Empresa", desc: "Aprenda a escolher nicho, público-alvo e estruturar seu negócio." },
    { icon: <Globe className="w-6 h-6 text-green-500" />, title: "Presença Online", desc: "Como criar site, redes sociais e autoridade digital." },
    { icon: <Users className="w-6 h-6 text-pink-500" />, title: "Tráfego e Clientes", desc: "Descubra estratégias para atrair seus primeiros clientes." },
    { icon: <Rocket className="w-6 h-6 text-purple-600" />, title: "Funil de Vendas", desc: "Transforme visitantes em clientes com um funil bem estruturado." },
    { icon: <TrendingUp className="w-6 h-6 text-indigo-600" />, title: "Crescimento", desc: "Organize, reinvista e escale sua empresa digital." }
  ];

  const checklist = [
    "Definir nicho e público-alvo",
    "Criar identidade visual",
    "Configurar site e redes sociais",
    "Produzir conteúdo relevante",
    "Montar funil de vendas",
    "Usar ferramentas de gestão",
    "Analisar e ajustar estratégias"
  ];

  const [completed, setCompleted] = useState([]);

  const toggleCheck = (item) => {
    setCompleted((prev) =>
      prev.includes(item) ? prev.filter((i) => i !== item) : [...prev, item]
    );
  };

  return (
    <div className="min-h-screen bg-white text-gray-900">
      {/* Hero Section */}
      <section className="text-center py-16 px-6 bg-gradient-to-r from-blue-600 to-indigo-600 text-white">
        <motion.h1 initial={{ opacity: 0, y: -20 }} animate={{ opacity: 1, y: 0 }} transition={{ duration: 0.8 }} className="text-4xl font-bold mb-4">
          Marketing Digital do Zero
        </motion.h1>
        <p className="text-lg max-w-2xl mx-auto mb-6">
          Guia prático para jovens empreendedores que querem construir sua própria empresa digital.
        </p>
        <Button size="lg" className="bg-yellow-400 text-black hover:bg-yellow-500">
          Baixar E-book Gratuitamente
        </Button>
      </section>

      {/* Capítulos */}
      <section className="py-16 px-6 max-w-5xl mx-auto">
        <h2 className="text-2xl font-bold text-center mb-10">O que você vai aprender</h2>
        <div className="grid md:grid-cols-3 gap-6">
          {chapters.map((c, i) => (
            <Card key={i} className="shadow-md hover:shadow-lg transition rounded-2xl">
              <CardContent className="p-6 text-center">
                <div className="flex justify-center mb-3">{c.icon}</div>
                <h3 className="font-semibold text-lg mb-2">{c.title}</h3>
                <p className="text-sm text-gray-600">{c.desc}</p>
              </CardContent>
            </Card>
          ))}
        </div>
      </section>

      {/* Checklist */}
      <section className="py-16 px-6 bg-gray-50">
        <h2 className="text-2xl font-bold text-center mb-10">Checklist Inicial</h2>
        <div className="max-w-xl mx-auto space-y-4">
          {checklist.map((item, i) => (
            <div key={i} onClick={() => toggleCheck(item)} className="flex items-center space-x-3 cursor-pointer p-3 bg-white rounded-xl shadow-sm hover:shadow-md transition">
              <CheckCircle className={`w-6 h-6 ${completed.includes(item) ? "text-green-500" : "text-gray-300"}`} />
              <span className={`${completed.includes(item) ? "line-through text-gray-500" : "text-gray-800"}`}>{item}</span>
            </div>
          ))}
        </div>
      </section>

      {/* Mentoria CTA */}
      <section className="py-20 px-6 text-center bg-gradient-to-r from-indigo-600 to-purple-600 text-white">
        <h2 className="text-3xl font-bold mb-4">Participe da Mentoria Gratuita</h2>
        <p className="max-w-2xl mx-auto mb-6">
          Quer ir além do e-book e receber acompanhamento exclusivo? Junte-se à minha mentoria gratuita no WhatsApp.
        </p>
        <Button size="lg" className="bg-yellow-400 text-black hover:bg-yellow-500">
          Entrar na Mentoria
        </Button>
      </section>
    </div>
  );
}
