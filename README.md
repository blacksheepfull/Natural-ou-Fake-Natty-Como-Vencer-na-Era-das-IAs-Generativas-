natty-or-not/
│
├── main.py
├── requirements.txt
├── README.md
├── prompts.json      # Prompts pré-definidos para inspiração
└── outputs/
openai
python-dotenv
OPENAI_API_KEY=sua_chave_aqui
{
    "texto": [
        "Escreva um texto natural e criativo sobre fitness e saúde.",
        "Crie uma história inspiradora de superação física, escrita de forma humana.",
        "Descreva uma rotina de treino de forma motivadora e realista."
    ],
    "imagem": [
        "Crie uma imagem de fisiculturista natural em treino, estilo realista.",
        "Desenhe uma pessoa saudável e atlética levantando pesos.",
        "Imagem estilizada de academia com iluminação natural."
    ]
}
import os
import json
import random
from datetime import datetime
from dotenv import load_dotenv
import openai
import base64

# Carregar chave da API
load_dotenv()
openai.api_key = os.getenv("OPENAI_API_KEY")

# Criar pasta de saída
if not os.path.exists("outputs"):
    os.makedirs("outputs")

# Carregar prompts de inspiração
with open("prompts.json", "r", encoding="utf-8") as f:
    prompts_data = json.load(f)

def gerar_prompt(tipo, prompt_usuario):
    """
    Combina o prompt do usuário com um prompt inspirador
    para criar um prompt final otimizado (prompt engineering).
    """
    prompt_inspiracao = random.choice(prompts_data[tipo])
    prompt_final = f"{prompt_usuario}\n\nInspire-se: {prompt_inspiracao}"
    return prompt_final

def gerar_texto(prompt):
    response = openai.ChatCompletion.create(
        model="gpt-4",
        messages=[
            {"role": "system", "content": "Você é um assistente criativo de IA, escrevendo textos realistas e naturais."},
            {"role": "user", "content": prompt}
        ],
        temperature=0.7,
        max_tokens=500
    )
    return response['choices'][0]['message']['content']

def gerar_imagem(prompt):
    response = openai.Image.create(
        prompt=prompt,
        n=1,
        size="512x512"
    )
    img_data = response['data'][0]['b64_json']
    nome_arquivo = f"outputs/imagem_{datetime.now().strftime('%Y%m%d_%H%M%S')}.png"
    with open(nome_arquivo, "wb") as f:
        f.write(base64.b64decode(img_data))
    return nome_arquivo

def main():
    print("💪 Natty or Not - Gerador Avançado com Prompt Engineering")
    prompt_texto = input("Digite o prompt para gerar texto: ")
    prompt_imagem = input("Digite o prompt para gerar imagem: ")

    # Criar prompts otimizados
    prompt_texto_final = gerar_prompt("texto", prompt_texto)
    prompt_imagem_final = gerar_prompt("imagem", prompt_imagem)

    # Gerar conteúdo
    print("\n📝 Gerando texto...")
    texto_gerado = gerar_texto(prompt_texto_final)
    nome_arquivo_texto = f"outputs/texto_{datetime.now().strftime('%Y%m%d_%H%M%S')}.txt"
    with open(nome_arquivo_texto, "w", encoding="utf-8") as f:
        f.write(texto_gerado)

    print("🖼 Gerando imagem...")
    arquivo_imagem = gerar_imagem(prompt_imagem_final)

    print("\n✅ Conteúdo gerado com sucesso!")
    print(f"- Texto salvo em: {nome_arquivo_texto}")
    print(f"- Imagem salva em: {arquivo_imagem}")

if __name__ == "__main__":
    main()


# 💪 Natty or Not - Gerador Avançado de Conteúdos com IA

## 📒 Descrição
Este projeto explora o potencial das **IAs Generativas** para criar conteúdos tão naturais que podem ser confundidos com produção humana. Inspirado no conceito de “Natty or Not” do fisiculturismo, aplicamos a analogia para gerar **textos e imagens realistas** usando IA.

O objetivo é criar um portfólio que demonstra habilidades em **prompt engineering, geração de textos, imagens e automação com Python**.

---

## 🤖 Tecnologias Utilizadas
- Python 3
- OpenAI GPT-4 (textos)
- OpenAI DALL·E (imagens)
- python-dotenv (variáveis de ambiente)
- Git & GitHub (versionamento)
- JSON (armazenamento de prompts)

---

## 🧐 Processo de Criação
1. Criei um script Python (`main.py`) que solicita prompts do usuário.
2. Implementei **prompt engineering** combinando prompts do usuário com prompts inspiradores pré-definidos (`prompts.json`).
3. Usei **GPT-4** para gerar textos realistas e **DALL·E** para gerar imagens realistas.
4. Todos os conteúdos gerados são salvos na pasta `outputs/` com timestamp para organização.
5. Estruturei o projeto para fácil replicação e submissão no GitHub.

---

## 🚀 Como Usar
1. Clone ou faça fork do repositório:
```bash
git clone https://github.com/seu-usuario/natty-or-not.git
pip install -r requirements.txt
OPENAI_API_KEY=sua_chave_aqui
python main.py
