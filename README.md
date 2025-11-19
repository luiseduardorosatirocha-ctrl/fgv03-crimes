# Aplicação de Análise de Crimes – FGV Direito Rio

Este repositório contém um aplicativo feito em **Python + Streamlit** para análise de dados criminais.

## URL do GitHub
https://github.com/luiseduardorosatirocha-ctrl/fgv-crimes

## URL da Base de Dados Utilizada
https://app.powerbi.com/view?r=eyJrIjoiYThmMDBkNTYtOGU0Zi00MjUxLWJiMzAtZjFlMmYzYTgwOTBlIiwidCI6ImViMDkwNDIwLTQ0NGMtNDNmNy05MWYyLTRiOGRhNmJmZThlMSJ9

Os dados foram exportados para CSV e utilizados na aplicação.

## Estrutura esperada do CSV

O arquivo CSV deve conter as seguintes colunas:

- tipo_crime  
- estado  
- ano  
- numero_registros  

## Como rodar o app localmente

```bash
pip install -r requirements.txt
streamlit run app.py
```
