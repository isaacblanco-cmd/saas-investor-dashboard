# 📊 SaaS Investor Dashboard

Un dashboard interactivo en **Streamlit** para monitorizar métricas clave de tu startup SaaS.  
Permite cargar un Excel con datos históricos y obtener en tiempo real:

- MRR / ARR totales y por plan  
- Clientes activos, nuevos, perdidos (churn)  
- Desglose **Net New MRR**: New, Expansion, Churn, Downgrade  
- **NRR y GRR** (mensuales y YTD)  
- **Quick Ratio** y crecimiento mensual  
- **Cohorts** de clientes por año de alta (retención aproximada FIFO)  
- **Valoración** por plan y total con múltiplos ajustables  
- Exportación de snapshot para inversores (Excel)

---

## 🚀 Instalación y despliegue

### Opción 1: Streamlit Cloud
1. Crea un nuevo repositorio en GitHub.  
2. Sube estos archivos:  
   - `app_stream_investor.py`  
   - `requirements.txt`  
   - (opcional) `README.md`  
3. En [Streamlit Cloud](https://streamlit.io/cloud), crea una app apuntando a **`app_stream_investor.py`**.  
4. Abre la app en el navegador y sube tu Excel de datos (`SaaS_Final_Template_COMPLETO.xlsx`).

### Opción 2: Local
```bash
git clone https://github.com/tu-org/saas-investor-dashboard.git
cd saas-investor-dashboard
pip install -r requirements.txt
streamlit run app_stream_investor.py
```

---

## 📂 Estructura del Excel

La app espera un archivo con al menos estas hojas:

### Hoja `Data`
| Date       | Plan            | New Customers | Lost Customers | Active Customers (optional) | Real MRR (optional €) |
|------------|-----------------|---------------|----------------|-----------------------------|-----------------------|
| 2023-01-01 | Academy/Starter | 2             | 0              | 2                           | 250                   |
| 2023-02-01 | Academy/Starter | 1             | 0              | 3                           | 375                   |

- **Active Customers (optional)**: si no rellenas, se calcula automáticamente como `prev + new − lost`.  
- **Real MRR (optional €)**: lo que pagan realmente los clientes (incluyendo descuentos).  

### Hoja `Prices`
| Plan            | Price MRR (€) | Price ARR (€) | Multiple (x ARR) |
|-----------------|---------------|---------------|------------------|
| Academy/Starter | 125           | 1500          | 8                |
| Basic           | 250           | 3000          | 8                |
| Advance         | 500           | 6000          | 9                |
| Pro             | 1000          | 12000         | 10               |

---

## 🖥️ Funcionalidades principales

- **Filtros por año** y **toggle YTD**  
- **KPIs**: Clientes activos, MRR, ARR, Net New MRR, Growth YTD, GRR YTD, NRR YTD  
- **Gráficos**:  
  - Evolución de MRR  
  - Desglose Net New (New, Expansion, Churn, Downgrade)  
- **Cohorts**: Retención por año de alta (FIFO de entradas/salidas)  
- **Valoración**: Por plan y total, con múltiplos editables en la propia app  
- **Export**: Snapshot Excel con métricas filtradas, valoración y datos enriquecidos  

---

## 📈 Ejemplo de métricas calculadas
- **Net New MRR** = New + Expansion − Churn − Downgrade  
- **Quick Ratio** = (New + Expansion) ÷ (Churn + Downgrade)  
- **GRR %** = (Start MRR − Churn − Downgrade) ÷ Start MRR  
- **NRR %** = (Start MRR + Expansion − Churn − Downgrade) ÷ Start MRR  

---

## 👥 Ideal para
- **C-Levels** que necesiten ver métricas financieras SaaS de un vistazo  
- **Inversores** que quieran analizar evolución de MRR, churn y valoración  
- **Equipos de Revenue** que monitoricen upsells, downgrades y cohorts  

---

📌 **Nota**: Los cálculos de expansión/downgrade se infieren automáticamente comparando el MRR real con altas/bajas declaradas.  
