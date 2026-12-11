# 🔐 CryptoLab – Laboratório de Criptografia

Aplicativo web desenvolvido para a atividade de recuperação **UC1 – Cybersegurança** (Pós em Cybersegurança – SENAI, 2026).
Demonstra, de forma visual e interativa, **criptografia simétrica**, **criptografia assimétrica**, uma **simulação de ataque (Eve)**,
**gráficos de desempenho** e **criptografia híbrida**.

**Autor:** Nícolas Otávio Gonçalves · **Instrutor:** Frederico Aguiar

## Tecnologias utilizadas

| Item | Escolha | Motivo |
|---|---|---|
| Linguagem | JavaScript (ES2020) + HTML + CSS | Roda direto no navegador, sem instalar nada |
| Biblioteca criptográfica | **Web Crypto API** (`crypto.subtle`) nativa do navegador | Implementação auditada e confiável; nenhuma criptografia "caseira" |
| Simétrica | **AES-256-GCM** (IV aleatório de 96 bits) | Confidencialidade + autenticação (detecta chave errada/adulteração) |
| Assimétrica | **RSA-2048 com OAEP e SHA-256** | Padrão recomendado para cifrar com RSA |
| Gráficos | SVG gerado pelo próprio código | Sem dependências externas; funciona offline |

## Como executar

1. Baixe ou clone o repositório.
2. Dê dois cliques em **`index.html`** (abre no Chrome, Edge ou Firefox atualizados).

Opcional (servidor local): `python -m http.server 8000` e acesse <http://localhost:8000>.
Também funciona no **GitHub Pages** (Settings → Pages → branch `main`), pois a Web Crypto exige HTTPS ou `localhost`/arquivo local.

## Funcionalidades

1. **Simétrica (AES-GCM):** digitar mensagem → gerar/informar chave de 256 bits → criptografar → exibir texto cifrado → descriptografar com a mesma chave → botão para testar **chave errada** (falha).
2. **Assimétrica (RSA-OAEP):** Bob gera par de chaves → chave pública exibida → Alice criptografa com a pública → Bob descriptografa com a privada → teste com **outra chave privada** (falha). A chave privada é criada como *não exportável*; há um botão que prova que ela não pode ser extraída.
3. **Eve (demonstração de segurança):** mostra mensagem original, conteúdo criptografado, o que Eve enxerga, as tentativas de descriptografia sem a chave correta e o resultado.
4. **Gráficos e análise:** testes com ~50, ~500 e ~2.000 caracteres; **Gráfico 1** (comparação de tempos de criptografia/descriptografia por método) e **Gráfico 2** (tamanho da mensagem × tempo); tabela, leitura automática dos resultados, escala logarítmica opcional e exportação em CSV.
5. **Híbrida:** chave AES aleatória cifra a mensagem; RSA protege apenas a chave AES; Bob recupera a chave AES e depois a mensagem (passos 1 a 6 da atividade).

## Estrutura

```
cryptolab/
├── index.html   # aplicação completa (HTML + CSS + JavaScript comentado)
├── README.md
└── .gitignore   # impede o envio acidental de chaves (*.pem, *.key, .env)
```

## Observações de segurança

- Nenhuma chave é enviada a servidores: tudo acontece localmente no navegador.
- As chaves existem apenas em memória e **nenhuma chave privada ou dado sensível é salvo ou publicado** neste repositório.
- RSA-OAEP com SHA-256 e chave de 2048 bits cifra no máximo **190 bytes** por operação (256 − 2×32 − 2). Para mensagens maiores usa-se a criptografia híbrida.
- Projeto didático: em sistemas reais, a troca de chaves e a gestão de certificados exigem protocolos como TLS.

## Publicando no GitHub

```bash
git init
git add .
git commit -m "CryptoLab - Laboratório de Criptografia"
git branch -M main
git remote add origin https://github.com/SEU_USUARIO/cryptolab.git
git push -u origin main
```
