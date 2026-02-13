# VORTEX-GLOBAL
import React, { useState, useEffect } from 'react';

// --- TRADUCCIONES VORTEX GLOBAL ---
const traducciones = {
  es: {
    welcome: "BIENVENIDO A VORTEX GLOBAL",
    tagline: "EL ESTÁNDAR MUNDIAL EN COMERCIO DIRECTO",
    reg: "Registro de Socio Corporativo",
    wallet: "CONFIGURACIÓN DE BILLETERA CRIPTO",
    btn: "ACTIVAR CUENTA GLOBAL",
    price: "Precio",
    earnings: "Tu Ganancia",
    contract: "Al registrarse, la empresa acepta que es responsable de la logística mundial."
  },
  en: {
    welcome: "WELCOME TO VORTEX GLOBAL",
    tagline: "THE GLOBAL STANDARD IN DIRECT COMMERCE",
    reg: "Corporate Partner Registration",
    wallet: "CRYPTO WALLET CONFIGURATION",
    btn: "ACTIVATE GLOBAL ACCOUNT",
    price: "Price",
    earnings: "Your Profit",
    contract: "By registering, the company accepts it is responsible for global logistics."
  },
  pt: {
    welcome: "BEM-VINDO À VORTEX GLOBAL",
    tagline: "O PADRÃO GLOBAL EM COMÉRCIO DIRETO",
    reg: "Registro de Parceiro Corporativo",
    wallet: "CONFIGURAÇÃO DE CARTEIRA CRIPTO",
    btn: "ATIVAR CONTA GLOBAL",
    price: "Preço",
    earnings: "Seu Lucro",
    contract: "Ao registrar-se, a empresa aceita que é responsável pela logística mundial."
  }
};

const VortexGlobalMultilenguaje = () => {
  const [lang, setLang] = useState('es'); // Idioma por defecto
  const [paso, setPaso] = useState(1);
  const [empresa, setEmpresa] = useState({ nombre: '', email: '', comision: 10, wallet: '' });
  const [productos, setProductos] = useState([]);
  const [nuevoProducto, setNuevoProducto] = useState({ nombre: '', precio: '' });

  // Detectar idioma del navegador automáticamente
  useEffect(() => {
    const browserLang = navigator.language.split('-')[0];
    if (traducciones[browserLang]) {
      setLang(browserLang);
    }
  }, []);

  const t = traducciones[lang];

  if (paso === 1) {
    return (
      <div style={styles.container}>
        <div style={styles.langPicker}>
            <button onClick={() => setLang('es')}>🇪🇸 ES</button>
            <button onClick={() => setLang('en')}>🇺🇸 EN</button>
            <button onClick={() => setLang('pt')}>🇧🇷 PT</button>
        </div>

        <header style={styles.header}>
          <h1 style={styles.logo}>VORTEX GLOBAL</h1>
          <p style={styles.tagline}>{t.tagline}</p>
        </header>
        
        <form style={styles.card} onSubmit={(e) => { e.preventDefault(); setPaso(2); }}>
          <h3 style={{textAlign: 'center'}}>{t.reg}</h3>
          <input style={styles.input} placeholder="Company Name" onChange={(e) => setEmpresa({...empresa, nombre: e.target.value})} required />
          <input style={styles.input} type="email" placeholder="Email" required />
          
          <div style={styles.cryptoSetup}>
            <label style={{fontSize: '0.8rem', fontWeight: 'bold', color: '#f2a900'}}>{t.wallet}</label>
            <input 
              style={{...styles.input, borderColor: '#f2a900', marginTop: '10px'}} 
              placeholder="Address (USDT / BTC / ETH)" 
              onChange={(e) => setEmpresa({...empresa, wallet: e.target.value})}
              required 
            />
          </div>
          
          <div style={styles.legalBox}><p>{t.contract}</p></div>
          <button type="submit" style={styles.boton}>{t.btn}</button>
        </form>
      </div>
    );
  }

  return (
    <div style={styles.container}>
      <header style={styles.header}>
        <h1 style={styles.logo}>VORTEX GLOBAL</h1>
        <p>{empresa.nombre} - Dashboard</p>
      </header>

      <div style={styles.grid}>
        <div style={styles.card}>
          <h4>Subir Producto</h4>
          <input style={styles.input} placeholder="Nombre" value={nuevoProducto.nombre} onChange={(e) => setNuevoProducto({...nuevoProducto, nombre: e.target.value})} />
          <input style={styles.input} placeholder={t.price} type="number" value={nuevoProducto.precio} onChange={(e) => setNuevoProducto({...nuevoProducto, precio: e.target.value})} />
          <button onClick={() => setProductos([...productos, {...nuevoProducto, id: Date.now()}])} style={{...styles.boton, background: '#1a2a6c'}}>LISTAR</button>
        </div>

        <div style={styles.card}>
          <h4>Inventario</h4>
          {productos.map(p => (
            <div key={p.id} style={styles.li}>
              <span>{p.nombre}</span>
              <span style={styles.tag}>{t.earnings}: ${(p.precio * 0.1).toFixed(2)}</span>
            </div>
          ))}
        </div>
      </div>
    </div>
  );
};

const styles = {
  container: { backgroundColor: '#0f172a', minHeight: '100vh', padding: '40px', fontFamily: 'sans-serif' },
  header: { textAlign: 'center', marginBottom: '40px', color: 'white' },
  logo: { fontSize: '2.5rem', letterSpacing: '3px' },
  tagline: { fontSize: '0.8rem', opacity: 0.8 },
  card: { backgroundColor: 'white', padding: '30px', borderRadius: '12px', maxWidth: '600px', margin: '0 auto' },
  input: { width: '100%', padding: '12px', marginBottom: '15px', borderRadius: '6px', border: '1px solid #ddd' },
  cryptoSetup: { backgroundColor: '#fff9eb', padding: '15px', borderRadius: '8px', marginBottom: '20px' },
  boton: { width: '100%', padding: '16px', background: '#22c55e', color: 'white', border: 'none', borderRadius: '6px', fontWeight: 'bold', cursor: 'pointer' },
  legalBox: { backgroundColor: '#f1f5f9', padding: '10px', fontSize: '11px', borderRadius: '6px', marginBottom: '20px' },
  grid: { display: 'grid', gridTemplateColumns: '1fr 1fr', gap: '20px' },
  li: { display: 'flex', justifyContent: 'space-between', padding: '10px 0', borderBottom: '1px solid #eee' },
  tag: { background: '#dcfce7', color: '#166534', padding: '3px 8px', borderRadius: '10px', fontSize: '12px' },
  langPicker: { position: 'absolute', top: '20px', right: '20px', display: 'flex', gap: '10px' }
};

export default VortexGlobalMultilenguaje;
