# Valve Surgery POAF Risk Calculator V3

This version is redesigned to match the approved preview layout:

- Top blue gradient title banner
- Left two-column patient input panel
- Right prediction dashboard with large probability, risk badge, gauge, and clinical interpretation
- SHAP explanation section below the score calculator

## Local Run

```bash
cd poaf_web_calculator_v3
pip install -r requirements.txt
streamlit run app.py
```

## Deployment

Upload the whole `poaf_web_calculator_v3` folder to GitHub and set the Streamlit main file path to:

```text
poaf_web_calculator_v3/app.py
```

The calculator is intended for research use only and should not replace clinical judgement.
