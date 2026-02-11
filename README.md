================================================================================
YIMIR - VIRTUAL INFLUENCER GENERATOR
================================================================================

Sistema avanzado de IA para generar influencers virtuales con avatares 
fotorrealistas, perfiles psicográficos complejos y motor de contenido coherente 
por nicho.

================================================================================
CARACTERÍSTICAS PRINCIPALES
================================================================================

✨ Generación de Avatares
   - DALL-E 3 y Hugging Face (Stable Diffusion XL)
   - Avatares fotorrealistas customizables
   
📝 Motor de Contenido
   - Captions temáticos coherentes
   - Narrativas semanales automáticas
   
📊 Analytics Dashboard
   - Estadísticas completas
   - Cálculo de ROI y predicciones de mercado
   
🎯 6 Nichos Temáticos
   - Fashion, Tech, Fitness, Lifestyle, Beauty, Food
   
🔄 Sistema Integrado
   - Automatización completa de perfiles + contenido

================================================================================
INSTALACIÓN
================================================================================

REQUISITOS:
- Python 3.8+
- OpenAI API Key (para DALL-E 3)
- Hugging Face Token (opcional, para Stable Diffusion XL)

SETUP:
1. Clonar repositorio:
   git clone https://github.com/imageGeneratorZZ/YIMIR-VirtualInfluencerGenerator.git
   cd YIMIR-VirtualInfluencerGenerator

2. Crear entorno virtual:
   python -m venv venv
   venv\Scripts\activate  (Windows)
   source venv/bin/activate  (Mac/Linux)

3. Instalar dependencias:
   pip install -r requirements.txt

4. Configurar variables de entorno:
   cp .env.example .env
   Edita .env con tus credenciales

================================================================================
USO RÁPIDO
================================================================================

GENERAR INFLUENCER INDIVIDUAL:

from generador_influencer import GeneradorInfluencer

gen = GeneradorInfluencer(api_key="tu-openai-key")
influencer = gen.generar_influencer(
    nombre="Sofia Chen",
    nicho="fashion",
    edad=26,
    genero="femenino"
)
print(influencer)

---

GENERAR INFLUENCER + CONTENIDO:

from integrador_yimir import IntegradorYIMIR

integrador = IntegradorYIMIR(api_key="tu-openai-key")
resultado = integrador.crear_influencer_completo(
    nombre="Marcus Strong",
    nicho="fitness",
    dias=7
)

---

GENERAR AVATAR CON HUGGING FACE:

from huggingface_generator import HuggingFaceAvatarGenerator

hf_gen = HuggingFaceAvatarGenerator()
avatar_path = hf_gen.generate_avatar_sdxl(
    name="Isabella Rose",
    niche="fitness",
    model_type="realistic"
)

================================================================================
PROMPTS OPTIMIZADOS POR NICHO
================================================================================

FITNESS:
Professional fitness influencer, athletic muscular build, confident pose, gym 
environment, studio lighting, photorealistic, 8k, detailed face, magazine cover 
quality, Canon 5D Mark IV

FASHION:
High fashion model, elegant pose, stylish outfit, luxury background, 
professional photography, magazine editorial, soft natural lighting, 
photorealistic, 8k quality, detailed makeup

TECH:
Tech entrepreneur, modern professional, tech gadgets background, creative 
workspace, natural lighting, approachable expression, realistic portrait, 8k, 
detailed features

LIFESTYLE:
Lifestyle influencer, outdoor setting, natural confident pose, trendy outfit, 
golden hour lighting, photorealistic, 8k, magazine quality, professional 
photography

BEAUTY:
Beauty influencer, glamorous makeup, professional studio lighting, perfect skin, 
luxury background, dramatic pose, photorealistic, 8k, editorial quality

FOOD:
Food blogger, holding gourmet dish, cozy restaurant setting, warm lighting, 
professional photography, appetizing composition, photorealistic, 8k

================================================================================
ARQUITECTURA
================================================================================

YIMIR/
├── generador_influencer.py      (Core: Genera perfiles virtuales)
├── motor_contenido.py           (Engine: Crea captions y narrativas)
├── integrador_yimir.py          (Orchestrator: Automatiza workflow)
├── analitica.py                 (Analytics: Estadísticas y ROI)
├── huggingface_generator.py     (Avatar generation - Stable Diffusion)
├── README.md
├── LICENSE
└── requirements.txt

================================================================================
BASE DE DATOS
================================================================================

YIMIR almacena datos en JSON:

- influencers_db.json     (Perfiles de influencers generados)
- content_db.json         (Contenido y narrativas semanales)
- analytics_db.json       (Estadísticas de rendimiento)

================================================================================
NICHOS DISPONIBLES
================================================================================

| Nicho     | Descripción              | Plantillas | Hashtags |
|-----------|--------------------------|-----------|----------|
| Fashion   | Moda y tendencias        | 35+       | 50+      |
| Tech      | Tecnología e innovación  | 40+       | 45+      |
| Fitness   | Salud y ejercicio        | 32+       | 48+      |
| Lifestyle | Estilo de vida general   | 38+       | 52+      |
| Beauty    | Belleza y skincare       | 36+       | 50+      |
| Food      | Gastronomía y recetas    | 34+       | 49+      |

================================================================================
CARACTERÍSTICAS AVANZADAS
================================================================================

ANALYTICS DASHBOARD:

from analitica import AnaliticaDashboard

dashboard = AnaliticaDashboard()
stats = dashboard.generar_reporte(
    influencer_id="sofia_chen_370",
    tipo="general"
)

---

EXPORTAR A MARKDOWN:

gen.exportar_influencer_markdown(influencer, "perfil_sofia.md")

---

BATCH GENERATION:

configs = [
    {"nombre": "Sofia Chen", "nicho": "fashion"},
    {"nombre": "Dev Silva", "nicho": "tech"},
    {"nombre": "Alex Martinez", "nicho": "fitness"}
]

for config in configs:
    influencer = gen.generar_influencer(**config)
    contenido = motor.generar_contenido_semanal(influencer)

================================================================================
CONFIGURACIÓN AVANZADA
================================================================================

Edita .env para customizar:

OPENAI_API_KEY=sk-...
HUGGINGFACE_TOKEN=hf_...
DESKTOP_OUTPUT_PATH=C:/Users/YourUser/Desktop/promt/
MODEL_TYPE=realistic
CONTENT_LANGUAGE=es

================================================================================
TROUBLESHOOTING
================================================================================

ERROR: "OPENAI_API_KEY not found"
- Verifica que .env está configurado correctamente
- Ejecuta: cat .env | grep OPENAI_API_KEY

ERROR: "Model Loading (503)"
- El modelo está cargándose en los servidores
- Espera 20-30 segundos y reintenta

AVATARES DE BAJA CALIDAD:
- Aumenta la guía de generación en huggingface_generator.py
- guidance_scale: 7.5 → 9.0
- num_inference_steps: 50 → 75

================================================================================
EJEMPLOS DE USO
================================================================================

CASO 1: GENERAR INFLUENCER FASHION

sofia = gen.generar_influencer(
    nombre="Sofia Chen",
    nicho="fashion",
    edad=26,
    genero="femenino",
    color_cabello="castaño",
    color_ojos="verde"
)
contenido = motor.generar_contenido_semanal(sofia, dias=7)
gen.guardar_influencer(sofia)

---

CASO 2: GENERAR MÚLTIPLES INFLUENCERS

influencers = integrador.crear_lote(
    cantidad=3,
    nichos=["fitness", "tech", "beauty"]
)

---

CASO 3: ANÁLISIS DE RENDIMIENTO

stats = dashboard.analizar_influencer("sofia_chen_370")
print(f"ROI: {stats['roi']}")
print(f"Engagement: {stats['engagement']}")

================================================================================
COMPARATIVA: COSTOS DE GENERACIÓN
================================================================================

| Método            | Costo      | Calidad     | Velocidad |
|-------------------|-----------|-----------|-----------|
| DALL-E 3 HD       | $0.08/img | ★★★★★    | ~10s      |
| Hugging Face Pro  | $9/mes    | ★★★★     | ~15s      |
| Hugging Face Free | Gratis    | ★★★★     | ~30s      |

================================================================================
RECURSOS
================================================================================

- Documentación Completa: ./docs/README.md
- Guía Hugging Face: ./HUGGINGFACE_GUIDE.md
- Quick Start: ./QUICK_START.py
- Prompts Engineering: ./prompts_library.md

================================================================================
LICENCIA
================================================================================

MIT License - Ver LICENSE para más detalles

================================================================================
CONTRIBUCIONES
================================================================================

Las contribuciones son bienvenidas. Para cambios mayores, abre un issue primero.

================================================================================
AUTOR
================================================================================

imageGeneratorZZ
GitHub: https://github.com/imageGeneratorZZ

================================================================================
ÚLTIMA ACTUALIZACIÓN: Febrero 2026
VERSIÓN: 1.1
STATUS: ✅ Producción
================================================================================
