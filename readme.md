mkdir insurance-claims-lakehouse- && cd insurance-claims-lakehouse-

mkdir -p data_generator notebooks/01_bronze notebooks/02_silver notebooks/03_gold sql docs
touch data_generator/.gitkeep notebooks/01_bronze/.gitkeep notebooks/02_silver/.gitkeep notebooks/03_gold/.gitkeep sql/.gitkeep docs/.gitkeep

cat << 'EOF' > .gitignore
__pycache__/
*.py[cod]
.venv/
venv/
.env
.ipynb_checkpoints/
.DS_Store
EOF

cat << 'EOF' > README.md
# Insurance Claims Lakehouse

An end-to-end Medallion Lakehouse architecture for insurance policy and claims processing.

## Project Structure
- `data_generator/`: Scripts for generating synthetic XML/JSON & MySQL data
- `notebooks/01_bronze/`: Raw-to-Bronze ingestion pipelines
- `notebooks/02_silver/`: Data cleaning, XML/JSON parsing, and SCD Type 2 transformations
- `notebooks/03_gold/`: Business aggregations, fact tables, and dimension models
- `sql/`: DDL scripts, watermark tables, and validation queries
- `docs/`: Architecture diagrams and technical notes
EOF

git init
git add .
git commit -m "Initial commit: scaffold medallion lakehouse structure"
git branch -M main
git remote add origin https://github.com
git push -u origin main
