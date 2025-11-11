# React + TypeScript + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

While this project uses React, Vite supports many popular JS frameworks. [See all the supported frameworks](https://vitejs.dev/guide/#scaffolding-your-first-vite-project).

## Deploy Your Own

Deploy your own Vite project with Vercel.

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/vercel/examples/tree/main/framework-boilerplates/vite-react&template=vite-react)

_Live Example: https://vite-react-example.vercel.app_

### Deploying From Your Terminal

You can deploy your new Vite project with a single command from your terminal using [Vercel CLI](https://vercel.com/download):

```shell
$ vercel
```
import React, { useState, useEffect } from 'react'; import { LineChart, Line, XAxis, YAxis, CartesianGrid, Tooltip, ResponsiveContainer } from 'recharts';

export default function App() { const [progress, setProgress] = useState(() => JSON.parse(localStorage.getItem('progress') || '[]')); const [weight, setWeight] = useState(''); const [date, setDate] = useState(''); const [daysLeft, setDaysLeft] = useState(() => { const stored = localStorage.getItem('freeTrialStart'); if (!stored) { const now = Date.now(); localStorage.setItem('freeTrialStart', now); return 7; } const diffDays = 7 - Math.floor((Date.now() - Number(stored)) / (1000 * 60 * 60 * 24)); return diffDays > 0 ? diffDays : 0; });

const motivationalPhrases = [ 'A mudança começa agora.', 'Você é mais forte do que imagina.', 'Cada passo conta, não desista.', 'Transforme esforço em resultado.', 'Seu corpo reflete suas escolhas.', 'Persistência é o caminho do sucesso.', 'Disciplina vence a motivação.', ]; const randomPhrase = motivationalPhrases[Math.floor(Math.random() * motivationalPhrases.length)];

useEffect(() => { localStorage.setItem('progress', JSON.stringify(progress)); }, [progress]);

useEffect(() => { const timer = setInterval(() => { const stored = localStorage.getItem('freeTrialStart'); if (stored) { const diffDays = 7 - Math.floor((Date.now() - Number(stored)) / (1000 * 60 * 60 * 24)); setDaysLeft(diffDays > 0 ? diffDays : 0); } }, 60000); return () => clearInterval(timer); }, []);

const addProgress = () => { if (!weight || !date) return; setProgress([...progress, { date, weight: parseFloat(weight) }]); setWeight(''); setDate(''); };

return ( <div className="min-h-screen bg-black text-yellow-400 flex flex-col items-center p-6 font-sans"> <h1 className="text-4xl font-bold mb-2">BeTheChange</h1> <p className="text-lg mb-6 italic">{randomPhrase}</p>

{daysLeft > 0 ? (
    <p className="mb-4">⏳ Teste grátis ativo — {daysLeft} dia(s) restante(s)</p>
  ) : (
    <a
      href="#"
      className="bg-yellow-500 text-black font-bold py-3 px-6 rounded-lg hover:bg-yellow-400 transition"
    >
      Assinar BeTheChange — R$19,90/mês
    </a>
  )}

  <div className="bg-gray-900 rounded-lg p-6 shadow-md w-full max-w-xl mt-6">
    <h2 className="text-2xl font-semibold mb-4">Registrar Progresso</h2>
    <div className="flex gap-2 mb-4">
      <input
        type="date"
        value={date}
        onChange={(e) => setDate(e.target.value)}
        className="border border-yellow-500 bg-black text-yellow-300 p-2 rounded w-1/2"
      />
      <input
        type="number"
        placeholder="Peso (kg)"
        value={weight}
        onChange={(e) => setWeight(e.target.value)}
        className="border border-yellow-500 bg-black text-yellow-300 p-2 rounded w-1/2"
      />
      <button
        onClick={addProgress}
        className="bg-yellow-500 text-black px-4 rounded font-bold hover:bg-yellow-400"
      >
        +
      </button>
    </div>

    <ResponsiveContainer width="100%" height={300}>
      <LineChart data={progress}>
        <CartesianGrid strokeDasharray="3 3" stroke="#555" />
        <XAxis dataKey="date" stroke="#FFD700" />
        <YAxis stroke="#FFD700" />
        <Tooltip contentStyle={{ backgroundColor: '#222', color: '#FFD700' }} />
        <Line type="monotone" dataKey="weight" stroke="#FFD700" strokeWidth={2} />
      </LineChart>
    </ResponsiveContainer>
  </div>

  <div className="bg-gray-900 rounded-lg p-6 shadow-md w-full max-w-xl mt-6">
    <h2 className="text-2xl font-semibold mb-4">Ideias de Dietas</h2>
    <ul className="list-disc list-inside text-yellow-300">
      <li>Comece o dia com proteína e frutas.</li>
      <li>Evite ultraprocessados durante a semana.</li>
      <li>Inclua legumes em todas as refeições.</li>
      <li>Hidrate-se: 2L de água por dia.</li>
    </ul>
  </div>

  <div className="bg-gray-900 rounded-lg p-6 shadow-md w-full max-w-xl mt-6 mb-8">
    <h2 className="text-2xl font-semibold mb-4">Exercícios em Casa</h2>
    <ul className="list-disc list-inside text-yellow-300">
      <li>Agachamento: 3x15 repetições</li>
      <li>Flexões: 3x10 repetições</li>
      <li>Prancha: 3x30 segundos</li>
      <li>Caminhada leve: 20 minutos</li>
    </ul>
  </div>
</
