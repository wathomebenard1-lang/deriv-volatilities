# deriv-volatilitiesimport streamlit as st
import time
import random

st.set_page_config(page_title="Trading Bot Terminal Simulator", page_icon="💻", layout="centered")

st.title("💻 Cyber Trading Terminal Simulator")
st.write("An alternating pattern bot simulation with dynamic color themes.")

# Sidebar Configuration
st.sidebar.header("⚙️ Simulation Settings")
theme = st.sidebar.selectbox("System Theme", ["Matrix Green", "Cyberpunk Pink", "Amber Classic", "Ice Blue"])
stake = st.sidebar.number_input("Stake Size ($)", min_value=1.0, max_value=1000.0, value=50.0)
payout_rate = st.sidebar.slider("Payout Rate (%)", min_value=50, max_value=100, value=95)

# Session States
if "running" not in st.session_state:
    st.session_state.running = False
if "balance" not in st.session_state:
    st.session_state.balance = 100.0
if "logs" not in st.session_state:
    st.session_state.logs = []

# Theme Style Mapping
themes = {
    "Matrix Green": {"bg": "#0a0a0a", "text": "#00ff00", "btn": "#00aa00"},
    "Cyberpunk Pink": {"bg": "#120118", "text": "#ff007f", "btn": "#b5005a"},
    "Amber Classic": {"bg": "#0f0b00", "text": "#ffb000", "btn": "#cc8800"},
    "Ice Blue": {"bg": "#000f14", "text": "#00d2ff", "btn": "#0099bb"}
}
current_style = themes[theme]

# UI Custom CSS Styling Injector
st.markdown(f"""
    <style>
    .stApp {{ background-color: {current_style['bg']}; color: {current_style['text']}; }}
    .terminal-box {{ background-color: #000000; border: 2px solid {current_style['text']}; padding: 15px; font-family: 'Courier New', monospace; border-radius: 5px; height: 350px; overflow-y: auto; margin-bottom: 20px; }}
    </style>
""", unsafe_html=True)

# Layout Columns
col1, col2 = st.columns([1, 1])
with col1:
    if st.button("▶️ START BOT", use_container_width=True):
        st.session_state.running = True
        st.session_state.balance = 100.0
        st.session_state.logs = ["🤖 [SYSTEM] Initialization complete. Starting balance set to $100.00 USD."]
with col2:
    if st.button("⏹️ STOP BOT", use_container_width=True):
        st.session_state.running = False
        st.session_state.logs.append("⚠️ [SYSTEM] Process terminated by user command.")

# Display Current Metrics
st.subheader(f"💰 Account Equity: ${st.session_state.balance:.2f} USD")

# Terminal Stream Logic Execution
terminal_placeholder = st.empty()

if st.session_state.running and len(st.session_state.logs) == 1:
    v_indices = ["Volatility 10 Index", "Volatility 50 Index", "Volatility 75 Index", "Volatility 100 Index"]
    current_bal = 100.0
    profit_amt = stake * (payout_rate / 100)
    
    # 7 cycles of alternating sequences (Win then Loss)
    for i in range(1, 8):
        if not st.session_state.running:
            break
            
        market = random.choice(v_indices)
        
        # --- WIN LINE ---
        current_bal += profit_amt
        win_msg = f"✨ [WIN] {market} Contract ID #{random.randint(200000,999999)} resolved. Stake: ${stake:.2f} | Profit: +${profit_amt:.2f} | Balance: ${current_bal:.2f}"
        st.session_state.logs.append(win_msg)
        st.session_state.balance = current_bal
        
        # Live refresh interface
        with terminal_placeholder.container():
            st.markdown(f'<div class="terminal-box">{"<br>".join(st.session_state.logs[::-1])}</div>', unsafe_html=True)
        time.sleep(1.2)
        
        # --- LOSS LINE ---
        if not st.session_state.running:
            break
        current_bal -= stake
        loss_msg = f"❌ [LOSS] {market} Contract ID #{random.randint(200000,999999)} resolved. Stake: ${stake:.2f} | Loss: -${stake:.2f} | Balance: ${current_bal:.2f}"
        st.session_state.logs.append(loss_msg)
        st.session_state.balance = current_bal
        
        with terminal_placeholder.container():
            st.markdown(f'<div class="terminal-box">{"<br>".join(st.session_state.logs[::-1])}</div>', unsafe_html=True)
        time.sleep(1.2)
        
    if st.session_state.running:
        st.session_state.logs.append("🏁 [FINISHED] Alternating 7-cycle test sequence complete.")
        st.session_state.running = False

# Fallback Render if idle
if not st.session_state.running or not st.session_state.logs:
    with terminal_placeholder.container():
        visible_logs = st.session_state.logs if st.session_state.logs else ["💻 System standby. Configure preferences and press START BOT to begin."]
        st.markdown(f'<div class="terminal-box">{"<br>".join(visible_logs[::-1])}</div>', unsafe_html=True)
