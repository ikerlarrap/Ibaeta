import streamlit as st

# 1. CONFIGURACIÓN DE LA PÁGINA
st.set_page_config(page_title="Ibaeta Kultur Etxea", page_icon="🏛️", layout="centered")

# 2. DISEÑO PERSONALIZADO (CSS) PARA HACERLA MÁS BONITA
st.markdown("""
<style>
    /* Ocultar el menú superior y el pie de página de Streamlit */
    #MainMenu {visibility: hidden;}
    footer {visibility: hidden;}
    header {visibility: hidden;}
    
    /* Estilos para el título principal */
    .titular {
        font-size: 42px;
        font-weight: 800;
        color: #1F618D;
        text-align: center;
        margin-bottom: 5px;
        font-family: 'Helvetica Neue', sans-serif;
    }
    /* Estilos para el subtítulo */
    .subtitular {
        font-size: 22px;
        color: #5D6D7E;
        text-align: center;
        margin-bottom: 30px;
        font-family: 'Helvetica Neue', sans-serif;
    }
</style>
""", unsafe_allow_html=True)

# 3. CABECERA VISUAL
st.markdown('<div class="titular">🏛️ Ibaetako Kultur Etxea eta Topagunea</div>', unsafe_allow_html=True)
st.markdown('<div class="subtitular">Ezagutzaren eta Komunitatearen Erdigune Berria</div>', unsafe_allow_html=True)

# Imagen principal
st.image("https://images.unsplash.com/photo-1517457373958-b7bdd4587205?auto=format&fit=crop&w=1200", use_container_width=True)

# 4. DATOS CLAVE (MÉTRICAS)
col1, col2, col3 = st.columns(3)
col1.metric("Biztanleak", "> 10.000")
col2.metric("Ikastetxeak", "3 (Ibai, Lizeoa, Elaiaenea)")
col3.metric("Kultur Etxe estaliak", "0")

st.divider()

# 5. ARGUMENTARIO
st.markdown("### 🎯 Auzo Bizi Baten Beharra")
st.write("Ibaetak eraldaketa demografiko izugarria izan du azken bi hamarkadetan. Milaka familia berri finkatu dira bertan, baina **ez dugu herritarrentzako aisialdi, kultura edota elkartze sozialerako espazio publiko estalirik.** Euria egiten duen arratsaldeetan ez dugu nora jo.")

st.markdown("### 📍 Gure Proposamena")
st.info("**Kokapen ezin hobea:** Espiritu Santuaren parrokiaren aurrez aurreko udal-lurzoru publikoa (Carlos Santamaría plaza eta Errotaburu artean). Eraikin jasangarri eta irekia.")

# 6. PESTAÑAS INTERACTIVAS (Para organizar mejor la información)
tab1, tab2, tab3 = st.tabs(["👶 Haur eta Nerabeak", "📚 Kultura eta Ezagutza", "🤝 Auzoko Eragileak"])

with tab1:
    st.write("#### Etorkizuneko belaunaldiak zaintzen")
    st.write("- **Txikigunea (0-4 urte):** Jolas librea eta psiko-motrizitatea lantzeko gunea, gurasoen sareak indartuz.")
    st.write("- **Haurtxokoa (5-11) eta Gaztelekua (12-17):** Aisialdi segurua eta hezitzailea eskola orduz kanpo, kaleko babesgabetasunari aurre egiteko.")

with tab2:
    st.write("#### Unibertsitate-Campusarekin sinergiak")
    st.write("- **Ikasketa gela eta liburutegia:** Ikasle zein herritarrentzat.")
    st.write("- **Gela balioanitzak:** Hitzaldiak, masterclass-ak, formatu txikiko kontzertuak eta zientzia-tailerrak jasotzeko.")

with tab3:
    st.write("#### Auzo-sarearen egoitza")
    st.write("- **Bulego partekatuak:** Jai batzordea, auzo-elkartea, mendi kluba eta gainerako eragileentzat. Materiala gordetzeko eta bilerak egiteko espazioa.")
    st.caption("*Legezko erantzukizun guztiak bermatzeko, proiektuaren kudeaketa-elkarteko bazkideak adinez nagusiak izango dira.*")

st.divider()

# 7. LLAMADA A LA ACCIÓN (Botón grande)
st.success("#### ✍️ Batu zaitez ekimenera!\nZure sinadura ezinbestekoa da Donostiako Udalari eskaera ofiziala egiteko.")
# Cambia esta URL por el enlace real de tu petición
st.link_button("Eman zure sinadura hemen", "https://www.change.org", use_container_width=True)
