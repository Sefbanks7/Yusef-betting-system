import streamlit as st
import pandas as pd
import numpy as np

# Page setup
st.set_page_config(page_title="Yusef's Dashboard", layout="wide")

# Title and intro
st.title("Real-Time Betting Dashboard")
st.write("Starter Streamlit app — add EV logic, edges, alerts, and live data here.")

# Example data
data = {
    "Team": ["Yankees", "Red Sox", "Dodgers"],
    "Edge": [0.05, -0.02, 0.12],
    "EV": [0.10, -0.03, 0.18]
}

df = pd.DataFrame(data)

# Display table
st.subheader("Example Data Table")
st.dataframe(df)
