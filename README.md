# 🧠 Treinador de Memorização

> ### 🌐 [▶ Acessar a Aplicação Online](https://fogacafernando.github.io/EnglishTraining/)

Aplicação web para memorizar textos e discursos de forma progressiva, com foco em aprendizado ativo de idiomas. Cole um texto, recupere as palavras uma a uma e ouça a pronúncia.

Tudo está em um único arquivo `index.html`, feito com HTML, CSS e JavaScript puro, sem dependências nem etapa de build.

## ✨ Funcionalidades

- Palavras ocultas com máscara proporcional ao número de letras, preservando a pontuação
- Revelação por palavra, por frase ou com um toque em qualquer palavra oculta
- Dica opcional com a primeira letra
- Modo de digitação (palavra completa ou inicial) com feedback visual
- Áudio pelo narrador do Google Tradutor ou pelas vozes do navegador
- Velocidades de 0.75x, 1.0x e 1.25x, com destaque da palavra durante a leitura
- Biblioteca de textos e progresso salvos no navegador (`localStorage`)
- Estatísticas ao concluir o texto
- Tema escuro e layout responsivo

## 🌍 Idiomas

Inglês (EUA e Reino Unido), português (Brasil), espanhol, francês, alemão e italiano.

## 🚀 Como usar

Acesse diretamente pelo link no topo ou **[abra a aplicação aqui](https://fogacafernando.github.io/EnglishTraining/)**.

Informe o título, escolha o idioma, cole o texto e clique em **Iniciar Treino**. Para rodar localmente, basta baixar o projeto e abrir o `index.html` no navegador.

## ⌨️ Atalhos de teclado

| Tecla | Ação |
|---|---|
| `Espaço` ou `→` | Próxima palavra |
| `Backspace` ou `←` | Voltar uma palavra |
| `Shift` + `→` | Avançar a frase |
| `R` | Ouvir palavra |
| `S` | Ouvir ou parar o trecho |
| `H` | Alternar a dica da primeira letra |

## 🔊 Sobre o áudio

- O narrador do Google Tradutor usa um **endpoint não oficial**, que pode mudar ou deixar de funcionar sem aviso. Seu uso está sujeito aos termos do Google.
- Esse narrador exige internet e envia ao Google o trecho a ser lido. Evite textos confidenciais.
- Se ele falhar, a aplicação tenta usar o sintetizador de voz do navegador (Web Speech API).
- Com o Google Tradutor, o destaque da palavra falada é estimado.

## 🛠️ Tecnologias

- HTML5
- CSS3
- JavaScript (ES6+)
- Web Speech API
- Web Storage API

## 👤 Autor

**Fernando de Melo Fogaça**  
Estudante de Desenvolvimento de Software Multiplataforma na Fatec Osasco.
