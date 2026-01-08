from flask import Flask

app = Flask(__name__)

# A configuração deve ficar encostada na margem esquerda
app.config['SECRET_KEY'] = 'dwfp' 

@app.route('/')
def home():
    return "apenas o início"

if __name__ == "__main__":
    # Use debug=True apenas no seu computador (desenvolvimento)
    # Servidores de produção ignoram este comando app.run()
    app.run(debug=True)


