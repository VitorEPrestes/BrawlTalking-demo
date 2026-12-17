# BrawlTalking

Chat em tempo real em que o visitante conversa com um personagem de Brawl Stars. Quem responde do outro lado é uma pessoa, por um painel de controle.

![Tela de escolha de personagem](imagens/personagens.png)

## Como surgiu

Fiz o BrawlTalking para uma brincadeira com amigos, que seria um vídeo para o meu canal no YouTube. A ideia era fazer meus amigos acreditarem que estavam conversando com uma IA que conhece muito sobre eles, mas quem respondia era eu, pelo painel.

Depois, eu planejava liberar o projeto para o público do canal também fazer essa pegadinha com os amigos deles. Sempre foi um projeto bobo, feito para a brincadeira.

## Como funciona

```mermaid
flowchart TD
    V[Visitante escolhe um personagem] -->|mensagem| S[Servidor]
    S -->|filtro de palavras| P[Painel do operador]
    P -->|resposta no papel do personagem| S
    S -->|tempo real| V
```

### O visitante conversa

![Conversa com a Mina](imagens/chat.png)

### O operador responde

![Painel do operador com a lista de conversas](imagens/painel.png)

## Recursos

- 10 personagens, com ranking dos mais procurados
- Mensagens e reações em tempo real
- Painel com fila de conversas, tempo de espera e métricas
- Moderação com filtro de palavras e bloqueio de apelidos
- Aviso ao visitante de que as mensagens são lidas por pessoas

## Tecnologias

Node.js sem dependências externas, JavaScript, HTML e CSS. O tempo real usa Server-Sent Events, em que o servidor envia as novidades para a página sem ela precisar recarregar.

---

As conversas das imagens são inventadas.

Todos os direitos reservados.

This material is unofficial and is not endorsed by Supercell. For more information see Supercell's Fan Content Policy: [www.supercell.com/fan-content-policy](https://www.supercell.com/fan-content-policy).
