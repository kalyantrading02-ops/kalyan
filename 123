import streamlit as st
import pandas as pd

# --- App Title ---
st.set_page_config(page_title="Investment Comparison Dashboard", layout="wide")
st.title("💰 Investment Comparison Dashboard")
st.write("Compare different investment options by risk, return, and time horizon.")

# --- Data ---
data = {
    "Instrument": [
        "Fixed Deposits", "Government Bonds", "Debt Mutual Fund", "Large Cap Equity",
        "Corporate Bond", "PPF", "National Savings Certificate", "Senior Citizen Savings Scheme",
        "Gold ETF", "Hybrid/Balance Mutual Funds", "Taxfree Bond", "REITS (Real Estate Investment Trust)",
        "Dividend Paying Blue Chip Stocks"
    ],
    "Risk Level": [
        "Very Low", "Very Low", "Very Low", "Very Low", "Moderate", "Very Low", "Very Low",
        "Very Low", "Very Low", "Moderate", "Low", "Moderate", "Moderate"
    ],
    "Expected Return (%)": [
        "6-7", "7-7.5", "7-9", "10", "7-9", "7.7", "7.7", "8", "10", "7-9", "5-6", "8-10", "9-11"
    ],
    "Time Horizon": [
        "1-3 Years", "3-5 Years", "3-5 Years", "5-10 Years", "3-5 Years", "10-15 Years",
        "5 Years", "5 Years", "5-8 Years", "5-7 Years", "10+ Years", "5-7 Years", "5-8 Years"
    ],
    "Tax Benefit (%)": [5, 7, 10, 11, 5, 10, 10, 10, 5, 10, 2, 3, 5]
}

df = pd.DataFrame(data)

# --- Sidebar Filters ---
st.sidebar.header("🔍 Filter Options")

risk_filter = st.sidebar.multiselect(
    "Select Risk Level",
    options=df["Risk Level"].unique(),
    default=df["Risk Level"].unique()
)

time_filter = st.sidebar.selectbox(
    "Select Time Horizon",
    options=["All"] + sorted(df["Time Horizon"].unique())
)

# --- Apply Filters ---
filtered_df = df[df["Risk Level"].isin(risk_filter)]
if time_filter != "All":
    filtered_df = filtered_df[filtered_df["Time Horizon"] == time_filter]

# --- Display Data ---
st.subheader("📊 Investment Options")
st.dataframe(filtered_df, use_container_width=True)

# --- Insights ---
st.subheader("📈 Key Insights")
avg_return = "7–9%"
st.write(f"✅ **Average Expected Return Range:** {avg_return}")
st.write("💡 **Best Long-Term Options:** PPF, Large Cap Equity, Blue Chip Stocks")
st.write("💼 **Best Low-Risk Short-Term Options:** Fixed Deposits, Government Bonds, Debt Mutual Funds")

# --- Footer ---
st.markdown("---")
st.caption("Created with ❤️ using Streamlit | Data source: User-provided table")

