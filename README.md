# app
import streamlit as st

# --------------------------------
# App Configuration
# --------------------------------
st.set_page_config(
    page_title="Cybersecurity Advisor",
    page_icon="🔐",
    layout="centered"
)

# --------------------------------
# Sidebar Navigation
# --------------------------------
st.sidebar.title("📂 Menu")
page = st.sidebar.radio(
    "Go to",
    ["🏠 Home", "🛡 Cybersecurity Advisor", "ℹ About App"]
)

# --------------------------------
# HOME PAGE
# --------------------------------
if page == "🏠 Home":
    st.title("🔐 Cybersecurity Suggestion System")
    st.markdown("### Welcome to the Cybersecurity Advisor App")

    st.write("""
    This application helps users understand **basic cybersecurity risks** and
    provides **step-by-step solutions** to stay safe online.

    ### 🔹 Features:
    ✔ Works Offline  
    ✔ User Friendly Interface  
    ✔ Password Security Tips  
    ✔ Network Safety Guidance  
    ✔ Social Media Protection  
    ✔ Designed for University Project  

    👉 Use the **menu on the left** to start.
    """)

    st.success("✅ This application runs completely offline.")

# --------------------------------
# CYBERSECURITY ADVISOR PAGE
# --------------------------------
elif page == "🛡 Cybersecurity Advisor":

    st.title("🛡 Cybersecurity Advisor")
    st.write("Select a category and issue to get security advice.")

    category = st.selectbox(
        "🔹 Select Category",
        ["Password Security", "Network Security", "Social Media Safety"]
    )

    data = {
        "Password Security": {
            "Weak Password": {
                "severity": "High",
                "steps": [
                    "Use at least 12 characters",
                    "Include uppercase, lowercase, numbers & symbols",
                    "Avoid names and birthdates",
                    "Use different passwords for each account",
                    "Enable two-factor authentication"
                ]
            },
            "Password Reuse": {
                "severity": "High",
                "steps": [
                    "Never reuse passwords",
                    "Use a password manager",
                    "Change passwords regularly",
                    "Enable login alerts"
                ]
            }
        },

        "Network Security": {
            "Public Wi-Fi Risk": {
                "severity": "High",
                "steps": [
                    "Avoid logging into sensitive accounts",
                    "Use VPN if available",
                    "Turn off file sharing",
                    "Use HTTPS websites only"
                ]
            },
            "Unsecured Router": {
                "severity": "Medium",
                "steps": [
                    "Change default router password",
                    "Enable WPA2/WPA3 encryption",
                    "Update router firmware",
                    "Disable WPS"
                ]
            }
        },

        "Social Media Safety": {
            "Oversharing Information": {
                "severity": "Medium",
                "steps": [
                    "Do not share phone number or address",
                    "Limit profile visibility",
                    "Avoid posting live location",
                    "Review privacy settings"
                ]
            },
            "Fake Profiles": {
                "severity": "High",
                "steps": [
                    "Do not accept unknown requests",
                    "Check profile activity",
                    "Report fake accounts",
                    "Enable 2-factor authentication"
                ]
            }
        }
    }

    issue = st.selectbox(
        "🔍 Select Issue",
        list(data[category].keys())
    )

    if st.button("🔎 Get Security Advice"):
        result = data[category][issue]

        st.markdown("---")

        if result["severity"] == "High":
            st.error(f"⚠ Severity Level: {result['severity']}")
        else:
            st.warning(f"⚠ Severity Level: {result['severity']}")

        st.subheader("✅ Step-by-Step Solution")
        for i, step in enumerate(result["steps"], 1):
            st.write(f"**{i}.** {step}")

# --------------------------------
# ABOUT PAGE
# --------------------------------
elif page == "ℹ About App":
    st.title("ℹ About This Application")

    st.write("""
    ### 📌 Project Title:
    **Cybersecurity Suggestion System**

    ### 🎯 Purpose:
    This application is designed to educate users about common cybersecurity risks 
    and provide preventive measures in a simple and user-friendly way.

    ### 🛠 Technologies Used:
    - Python
    - Streamlit
    - Offline Knowledge Base

    ### 🎓 Academic Use:
    - University Project
    - Cybersecurity Awareness
    - Beginner Friendly

    ### 👨‍💻 Developed By:
    Student Project – Cybersecurity Domain
    """)

    st.success("✔ 100% Offline Application")

# --------------------------------
# Footer
# --------------------------------
st.markdown("---")
st.caption("🔐 Cybersecurity Advisor App | University Project | Offline System")
