<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>MarketMatch Pro - Red Global de Expertos</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- React & ReactDOM -->
    <script src="https://unpkg.com/react@18/umd/react.production.min.js"></script>
    <script src="https://unpkg.com/react-dom@18/umd/react-dom.production.min.js"></script>
    <!-- Babel para JSX -->
    <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;600;700;800&display=swap');
        
        :root {
            --accent: #f59e0b;
            --accent-hover: #fbbf24;
            --bg-dark: #020202;
        }

        body { 
            font-family: 'Plus Jakarta Sans', sans-serif; 
            background-color: var(--bg-dark); 
            color: #ffffff;
            overflow-x: hidden;
            -webkit-font-smoothing: antialiased;
        }

        .scrollbar-hide::-webkit-scrollbar { display: none; }
        
        /* Contraste mejorado para tarjetas */
        .glass { 
            background: rgba(15, 15, 15, 0.8); 
            backdrop-filter: blur(12px); 
            border: 1px solid rgba(255, 255, 255, 0.12); 
        }

        .gradient-text { 
            background: linear-gradient(to right, #f59e0b, #fbbf24); 
            -webkit-background-clip: text; 
            -webkit-text-fill-color: transparent; 
        }

        .card-hover {
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
        }

        .card-hover:hover { 
            border-color: rgba(245, 158, 11, 0.5); 
            transform: translateY(-4px);
            background: rgba(25, 25, 25, 0.9);
        }

        select option {
            background-color: #111;
            color: white;
        }

        /* Mejora de legibilidad para textos secundarios */
        .text-dim { color: rgba(255, 255, 255, 0.65); }
        .text-muted { color: rgba(255, 255, 255, 0.45); }
    </style>
</head>
<body>
    <div id="root"></div>

    <script type="text/babel">
        const { useState, useEffect, useRef } = React;
        
        const apiKey = ""; 

        const DATA_GEOGRAPHY = {
            "América": {
                "México": ["CDMX", "Monterrey", "Guadalajara", "Puebla", "Cancún"],
                "Colombia": ["Bogotá", "Medellín", "Cali", "Barranquilla", "Cartagena"],
                "Argentina": ["Buenos Aires", "Córdoba", "Rosario", "Mendoza", "Salta"],
                "Brasil": ["São Paulo", "Río de Janeiro", "Brasilia", "Curitiba"],
                "USA": ["New York", "Los Angeles", "Miami", "Austin", "Chicago"],
                "Chile": ["Santiago", "Valparaíso", "Concepción"],
                "Perú": ["Lima", "Arequipa", "Cusco"],
                "Canadá": ["Toronto", "Vancouver", "Montreal"]
            },
            "Europa": {
                "España": ["Madrid", "Barcelona", "Valencia", "Sevilla", "Bilbao"],
                "Francia": ["París", "Lyon", "Marsella", "Burdeos", "Niza"],
                "Italia": ["Roma", "Milán", "Nápoles", "Florencia", "Venecia"],
                "Reino Unido": ["Londres", "Manchester", "Birmingham", "Liverpool"],
                "Alemania": ["Berlín", "Múnich", "Hamburgo", "Frankfurt"],
                "Portugal": ["Lisboa", "Oporto"],
                "Suiza": ["Zúrich", "Ginebra"]
            },
            "Asia/Oceanía": {
                "Japón": ["Tokio", "Osaka", "Kioto", "Yokohama"],
                "Australia": ["Sydney", "Melbourne", "Brisbane", "Perth"],
                "China": ["Beijing", "Shanghai", "Shenzhen"],
                "Corea del Sur": ["Seúl", "Busan"],
                "Singapur": ["Singapur"],
                "Emiratos Árabes": ["Dubai", "Abu Dhabi"]
            },
            "África": {
                "Sudáfrica": ["Ciudad del Cabo", "Johannesburgo"],
                "Egipto": ["El Cairo"],
                "Marruecos": ["Casablanca", "Marrakech"]
            }
        };

        const CATEGORIES = [
            { id: 'f1', name: 'Fórmula 1 & Motorsport' },
            { id: 'sports', name: 'Deportes de Élite' },
            { id: 'fashion', name: 'Moda & Luxury Retail' },
            { id: 'tech', name: 'IA & Desarrollo Software' },
            { id: 'crypto', name: 'Web3 & Blockchain' },
            { id: 'gastronomy', name: 'Gastronomía & Michelin' },
            { id: 'realestate', name: 'Bienes Raíces de Lujo' },
            { id: 'petshop', name: 'Pet Care Premium' },
            { id: 'marketing', name: 'Growth Marketing & RRSS' },
            { id: 'finance', name: 'Finanzas & Venture Capital' }
        ];

        const MALE_NAMES = ["Carlos", "Juan", "Diego", "Andrés", "Ricardo", "Fernando", "Mateo", "Hugo", "Javier", "Nicolás", "Sebastián"];
        const FEMALE_NAMES = ["Mariana", "Elena", "Lucía", "Sofía", "Valeria", "Isabel", "Camila", "Gabriela", "Natalia", "Beatriz"];
        const LAST_NAMES = ["García", "Rodríguez", "López", "Martínez", "Pérez", "Sánchez", "González", "Torres", "Ramírez", "Ruiz"];

        const generateProfiles = (category, isJunior, count = 12) => {
            return Array.from({ length: count }, (_, i) => {
                const isFemale = Math.random() > 0.5;
                const firstName = isFemale ? FEMALE_NAMES[Math.floor(Math.random() * FEMALE_NAMES.length)] : MALE_NAMES[Math.floor(Math.random() * MALE_NAMES.length)];
                const lastName = LAST_NAMES[Math.floor(Math.random() * LAST_NAMES.length)];
                const rating = (isJunior ? 3.8 + Math.random() * 1.2 : 4.7 + Math.random() * 0.3).toFixed(1);
                const genderSlug = isFemale ? 'women' : 'men';
                const photoId = Math.floor(Math.random() * 95);

                return {
                    id: Math.random(),
                    name: `${firstName} ${lastName}`,
                    rating: parseFloat(rating),
                    experience: isJunior ? `${Math.floor(Math.random() * 18) + 2} meses` : `${Math.floor(Math.random() * 20) + 5} años`,
                    photo: `https://randomuser.me/api/portraits/${genderSlug}/${photoId}.jpg`,
                    isJunior
                };
            });
        };

        const App = () => {
            const [step, setStep] = useState('search');
            const [filters, setFilters] = useState({ continent: '', country: '', city: '', category: '' });
            const [results, setResults] = useState({ seniors: [], juniors: [] });
            const [selectedSpecialist, setSelectedSpecialist] = useState(null);
            const [chatMessages, setChatMessages] = useState([]);
            const [inputValue, setInputValue] = useState('');
            const [isTyping, setIsTyping] = useState(false);
            const chatEndRef = useRef(null);

            useEffect(() => { chatEndRef.current?.scrollIntoView({ behavior: 'smooth' }); }, [chatMessages]);
            useEffect(() => { if (window.lucide) window.lucide.createIcons(); }, [step, results, selectedSpecialist]);

            const handleSearch = () => {
                if (filters.country && filters.city && filters.category) {
                    setStep('loading');
                    setTimeout(() => {
                        setResults({ 
                            seniors: generateProfiles(filters.category, false, 15), 
                            juniors: generateProfiles(filters.category, true, 10) 
                        });
                        setStep('results');
                    }, 1200);
                }
            };

            const openChat = (spec) => {
                setSelectedSpecialist(spec);
                setChatMessages([{ 
                    role: 'ai', 
                    text: `Hola, soy especialista en ${CATEGORIES.find(c => c.id === filters.category).name}. He gestionado proyectos en ${filters.city} con éxito. ¿Cómo puedo asesorarte hoy?` 
                }]);
                setStep('chat');
            };

            const sendMessage = async () => {
                if (!inputValue.trim()) return;
                const userMsg = { role: 'user', text: inputValue };
                setChatMessages(prev => [...prev, userMsg]);
                setInputValue('');
                setIsTyping(true);

                try {
                    const response = await fetch(`https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-09-2025:generateContent?key=${apiKey}`, {
                        method: 'POST',
                        headers: { 'Content-Type': 'application/json' },
                        body: JSON.stringify({
                            contents: [{ parts: [{ text: `El cliente dice: "${inputValue}". Responde como consultor experto en ${filters.category}, breve (2 líneas máx), NO digas tu nombre y termina con una pregunta sobre objetivos o presupuesto.` }] }],
                            systemInstruction: { parts: [{ text: `Eres un consultor senior internacional. Responde de forma ejecutiva y técnica. Nunca menciones tu nombre.` }] }
                        })
                    });
                    const data = await response.json();
                    const text = data.candidates?.[0]?.content?.parts?.[0]?.text || "¿Qué presupuesto y plazos han definido para este requerimiento?";
                    setChatMessages(prev => [...prev, { role: 'ai', text }]);
                } catch (e) {
                    setChatMessages(prev => [...prev, { role: 'ai', text: "Entendido. ¿Para cuándo requiere tener operativa esta solución?" }]);
                } finally {
                    setIsTyping(false);
                }
            };

            return (
                <div className="min-h-screen flex flex-col pb-12">
                    <header className="p-6 border-b border-white/10 sticky top-0 bg-black/90 backdrop-blur-xl z-50">
                        <div className="max-w-6xl mx-auto flex justify-between items-center">
                            <div className="flex items-center gap-3 cursor-pointer group" onClick={() => setStep('search')}>
                                <div className="bg-amber-500 w-10 h-10 rounded-xl flex items-center justify-center font-black text-black group-hover:rotate-6 transition-transform">M</div>
                                <h1 className="text-2xl font-black uppercase tracking-tighter">Market<span className="text-amber-500">Match</span></h1>
                            </div>
                            {step !== 'search' && (
                                <button onClick={() => setStep('search')} className="text-[11px] font-bold uppercase tracking-widest text-white/60 hover:text-amber-500 transition-colors flex items-center gap-2">
                                    <i data-lucide="arrow-left" className="w-4 h-4"></i> Nueva Búsqueda
                                </button>
                            )}
                        </div>
                    </header>

                    <main className="flex-1 max-w-6xl mx-auto w-full px-6">
                        {step === 'search' && (
                            <div className="py-16 space-y-12 animate-in fade-in slide-in-from-bottom-4 duration-700">
                                <div className="text-center space-y-4">
                                    <h2 className="text-5xl md:text-7xl font-extrabold uppercase tracking-tighter leading-tight">
                                        Estrategia <br /><span className="gradient-text">Sin Fronteras</span>
                                    </h2>
                                    <p className="text-dim max-w-xl mx-auto text-lg">
                                        Acceso instantáneo a la red más exclusiva de consultores y talentos emergentes.
                                    </p>
                                </div>

                                <div className="glass p-8 md:p-12 rounded-[2.5rem] max-w-4xl mx-auto shadow-2xl">
                                    <div className="grid md:grid-cols-2 gap-8">
                                        <div className="space-y-4">
                                            <h3 className="text-[11px] font-black uppercase tracking-[0.2em] text-amber-500 border-b border-white/10 pb-2">Ubicación Global</h3>
                                            <div className="space-y-4">
                                                <select className="w-full bg-white/5 border border-white/20 p-4 rounded-xl outline-none focus:border-amber-500 text-white font-semibold transition-all" onChange={(e) => setFilters({...filters, continent: e.target.value})}>
                                                    <option value="">Continente...</option>
                                                    {Object.keys(DATA_GEOGRAPHY).map(c => <option key={c} value={c}>{c}</option>)}
                                                </select>
                                                <select className="w-full bg-white/5 border border-white/20 p-4 rounded-xl outline-none focus:border-amber-500 text-white font-semibold transition-all" onChange={(e) => setFilters({...filters, country: e.target.value})}>
                                                    <option value="">País...</option>
                                                    {filters.continent && Object.keys(DATA_GEOGRAPHY[filters.continent]).map(c => <option key={c} value={c}>{c}</option>)}
                                                </select>
                                                <select className="w-full bg-white/5 border border-white/20 p-4 rounded-xl outline-none focus:border-amber-500 text-white font-semibold transition-all" onChange={(e) => setFilters({...filters, city: e.target.value})}>
                                                    <option value="">Ciudad...</option>
                                                    {filters.country && DATA_GEOGRAPHY[filters.continent][filters.country].map(c => <option key={c} value={c}>{c}</option>)}
                                                </select>
                                            </div>
                                        </div>
                                        <div className="space-y-4">
                                            <h3 className="text-[11px] font-black uppercase tracking-[0.2em] text-amber-500 border-b border-white/10 pb-2">Especialización</h3>
                                            <div className="space-y-4">
                                                <select className="w-full bg-white/5 border border-white/20 p-4 rounded-xl outline-none focus:border-amber-500 text-white font-semibold transition-all h-[124px]" onChange={(e) => setFilters({...filters, category: e.target.value})}>
                                                    <option value="">Selecciona área técnica...</option>
                                                    {CATEGORIES.map(c => <option key={c.id} value={c.id}>{c.name}</option>)}
                                                </select>
                                                <button 
                                                    onClick={handleSearch} 
                                                    className="w-full bg-amber-500 hover:bg-white text-black font-black p-4 rounded-xl uppercase tracking-widest transition-all shadow-xl shadow-amber-500/10 flex items-center justify-center gap-3 group"
                                                >
                                                    <i data-lucide="globe" className="w-5 h-5 group-hover:rotate-12 transition-transform"></i> Escanear Nodos
                                                </button>
                                            </div>
                                        </div>
                                    </div>
                                </div>
                            </div>
                        )}

                        {step === 'loading' && (
                            <div className="h-[60vh] flex flex-col items-center justify-center space-y-8 animate-pulse">
                                <div className="w-20 h-20 border-t-4 border-amber-500 rounded-full animate-spin"></div>
                                <div className="text-center space-y-2">
                                    <p className="text-amber-500 font-black uppercase tracking-[0.4em] text-[12px]">Conectando con {filters.city}...</p>
                                    <p className="text-muted text-[10px] uppercase tracking-widest">Extrayendo perfiles verificados</p>
                                </div>
                            </div>
                        )}

                        {step === 'results' && (
                            <div className="py-12 space-y-20 animate-in fade-in slide-in-from-bottom-6 duration-800">
                                <div>
                                    <div className="flex items-center justify-between mb-10">
                                        <h2 className="text-3xl font-black uppercase tracking-tighter flex items-center gap-4">
                                            <span className="bg-amber-500/10 p-3 rounded-2xl"><i data-lucide="crown" className="text-amber-500 w-6 h-6"></i></span> 
                                            Expertos <span className="text-amber-500">Senior</span>
                                        </h2>
                                        <div className="text-right">
                                            <p className="text-dim text-xs font-bold uppercase tracking-widest">{filters.city}, {filters.country}</p>
                                            <p className="text-muted text-[10px] uppercase">{CATEGORIES.find(c => c.id === filters.category).name}</p>
                                        </div>
                                    </div>
                                    <div className="grid lg:grid-cols-2 gap-6">
                                        {results.seniors.map(s => (
                                            <div key={s.id} className="glass p-6 rounded-[2rem] flex items-center justify-between card-hover group">
                                                <div className="flex items-center gap-6">
                                                    <div className="relative">
                                                        <img src={s.photo} className="w-20 h-20 rounded-2xl object-cover border-2 border-white/5 group-hover:border-amber-500/40 transition-all" />
                                                        <div className="absolute -top-2 -right-2 bg-amber-500 text-black text-[9px] font-black px-2 py-0.5 rounded-full shadow-lg">ELITE</div>
                                                    </div>
                                                    <div>
                                                        <p className="font-extrabold text-xl mb-1">{s.name}</p>
                                                        <div className="flex items-center gap-4">
                                                            <div className="flex items-center text-amber-400 bg-amber-400/10 px-2 py-0.5 rounded-md">
                                                                <i data-lucide="star" className="w-3 h-3 fill-amber-400"></i>
                                                                <span className="text-xs font-black ml-1">{s.rating}</span>
                                                            </div>
                                                            <span className="text-[11px] text-dim font-semibold uppercase tracking-wider">{s.experience} experiencia</span>
                                                        </div>
                                                    </div>
                                                </div>
                                                <button onClick={() => openChat(s)} className="bg-white hover:bg-amber-500 text-black font-black px-6 py-3 rounded-xl text-[11px] uppercase transition-all shadow-md">Chat</button>
                                            </div>
                                        ))}
                                    </div>
                                </div>

                                <div className="pt-10 border-t border-white/5">
                                    <h2 className="text-2xl font-black uppercase tracking-tighter mb-10 flex items-center gap-4 text-white/70">
                                        <span className="bg-blue-500/10 p-3 rounded-2xl"><i data-lucide="zap" className="text-blue-500 w-6 h-6"></i></span> 
                                        Potencial <span className="text-blue-500">Emergente</span>
                                    </h2>
                                    <div className="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-5 gap-6">
                                        {results.juniors.map(j => (
                                            <div key={j.id} className="glass p-5 rounded-[2rem] flex flex-col items-center text-center space-y-4 card-hover">
                                                <img src={j.photo} className="w-16 h-16 rounded-full border-2 border-blue-500/20" />
                                                <div className="space-y-1">
                                                    <p className="font-bold text-sm text-white">{j.name}</p>
                                                    <p className="text-[10px] text-blue-400 font-black uppercase tracking-tighter">{j.experience}</p>
                                                </div>
                                                <button onClick={() => openChat(j)} className="w-full bg-white/5 hover:bg-blue-500 text-white hover:text-white transition-all py-2.5 rounded-xl text-[10px] font-black uppercase tracking-widest border border-white/5">Contactar</button>
                                            </div>
                                        ))}
                                    </div>
                                </div>
                            </div>
                        )}

                        {step === 'chat' && (
                            <div className="max-w-4xl mx-auto py-6 animate-in zoom-in-95 duration-500">
                                <div className="glass h-[750px] rounded-[3rem] flex flex-col overflow-hidden shadow-2xl relative">
                                    {/* Cabecera Chat */}
                                    <div className="p-6 border-b border-white/10 flex items-center justify-between bg-white/5">
                                        <div className="flex items-center gap-5">
                                            <div className="relative">
                                                <img src={selectedSpecialist.photo} className="w-14 h-14 rounded-2xl object-cover border-2 border-amber-500/30" />
                                                <div className="absolute -bottom-1 -right-1 w-4 h-4 bg-green-500 border-2 border-black rounded-full"></div>
                                            </div>
                                            <div>
                                                <p className="font-black text-xl leading-tight">{selectedSpecialist.name}</p>
                                                <div className="flex items-center gap-2">
                                                    <span className="text-[10px] text-amber-500 font-black uppercase tracking-widest">
                                                        {selectedSpecialist.isJunior ? 'Consultor Asociado' : 'Partner Senior'}
                                                    </span>
                                                    <span className="w-1 h-1 bg-white/20 rounded-full"></span>
                                                    <span className="text-[10px] text-dim uppercase">{filters.city}</span>
                                                </div>
                                            </div>
                                        </div>
                                        <button onClick={() => setStep('results')} className="p-3 hover:bg-white/10 rounded-full text-dim hover:text-white transition-all"><i data-lucide="x" className="w-6 h-6"></i></button>
                                    </div>
                                    
                                    {/* Cuerpo Chat */}
                                    <div className="flex-1 overflow-y-auto p-8 space-y-6 scrollbar-hide bg-gradient-to-b from-transparent to-black/20">
                                        {chatMessages.map((m, i) => (
                                            <div key={i} className={`flex ${m.role === 'user' ? 'justify-end' : 'justify-start'}`}>
                                                <div className={`max-w-[75%] p-6 rounded-[2rem] text-[15px] font-medium leading-relaxed shadow-lg ${m.role === 'user' ? 'bg-amber-500 text-black font-bold rounded-tr-none' : 'glass rounded-tl-none border-white/5 text-white'}`}>
                                                    {m.text}
                                                </div>
                                            </div>
                                        ))}
                                        {isTyping && (
                                            <div className="flex gap-2 ml-4 p-3 glass rounded-full w-fit">
                                                <div className="w-2 h-2 bg-amber-500 rounded-full animate-bounce"></div>
                                                <div className="w-2 h-2 bg-amber-500 rounded-full animate-bounce [animation-delay:0.2s]"></div>
                                                <div className="w-2 h-2 bg-amber-500 rounded-full animate-bounce [animation-delay:0.4s]"></div>
                                            </div>
                                        )}
                                        <div ref={chatEndRef} />
                                    </div>

                                    {/* Input Chat */}
                                    <div className="p-8 border-t border-white/10 bg-black/60 flex gap-4">
                                        <input 
                                            type="text" 
                                            className="flex-1 bg-white/5 border border-white/20 rounded-2xl px-8 py-5 text-sm outline-none focus:border-amber-500 focus:bg-white/10 transition-all placeholder:text-muted" 
                                            placeholder="Describa los objetivos de su proyecto..."
                                            value={inputValue}
                                            onChange={(e) => setInputValue(e.target.value)}
                                            onKeyPress={(e) => e.key === 'Enter' && sendMessage()}
                                            disabled={isTyping}
                                        />
                                        <button onClick={sendMessage} className="bg-amber-500 text-black p-5 rounded-2xl hover:bg-white transition-all shadow-xl shadow-amber-500/20 disabled:opacity-50 group" disabled={isTyping || !inputValue.trim()}>
                                            <i data-lucide="send" className="w-6 h-6 group-hover:translate-x-1 group-hover:-translate-y-1 transition-transform"></i>
                                        </button>
                                    </div>
                                </div>
                            </div>
                        )}
                    </main>

                    <footer className="mt-20 py-10 border-t border-white/5">
                        <div className="max-w-6xl mx-auto px-6 flex flex-col md:flex-row justify-between items-center gap-6">
                            <div className="text-left">
                                <p className="opacity-20 text-[9px] font-black uppercase tracking-[1.5em] mb-2">MarketMatch Global Hub</p>
                                <p className="text-[11px] text-muted font-medium">© 2026 Inteligencia de Mercado Descentralizada.</p>
                            </div>
                            <div className="flex gap-8 text-[10px] font-bold uppercase tracking-widest text-muted">
                                <span className="hover:text-amber-500 cursor-pointer transition-colors">Privacidad</span>
                                <span className="hover:text-amber-500 cursor-pointer transition-colors">Términos</span>
                                <span className="hover:text-amber-500 cursor-pointer transition-colors">Soporte</span>
                            </div>
                        </div>
                    </footer>
                </div>
            );
        };

        const root = ReactDOM.createRoot(document.getElementById('root'));
        root.render(<App />);
    </script>
</body>
</html>
