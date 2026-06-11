# 📅 Gerador de Agenda — convites para Google Agenda e Microsoft Teams

Ferramenta de uma página (**HTML/CSS/JS puro**, sem servidor) que cria um arquivo de
calendário (`.ics`) com as datas que você escolher e gera **dois links de assinatura**:
um para o **Google Agenda** e outro para o **Microsoft Teams/Outlook**.

Quem receber o link clica uma vez e **todas as datas** entram na agenda dele.

---

## 📁 Arquivos do projeto

| Arquivo | Para que serve |
|---|---|
| `gerador-agenda.html` | **A ferramenta.** Abra no navegador para criar os convites. |
| `aulas.ics` | Exemplo de calendário já gerado. |
| `agenda.html` | Versão antiga (datas fixas, só de referência). |
| `link.md` | Anotações técnicas sobre por que usamos GitHub Pages. |

---

## 🧭 Visão geral (o caminho completo)

```
Preencher o formulário  →  Baixar o aulas.ics  →  Publicar no GitHub Pages  →  Copiar os links  →  Enviar para as pessoas
```

> **Por que precisa do GitHub?** Os links do Google e do Teams não carregam um arquivo
> do seu computador — eles apontam para um **endereço público na internet**. O GitHub Pages
> é uma forma gratuita de hospedar o `.ics` num endereço que o Google e o Teams conseguem ler
> (ele entrega o arquivo como `text/calendar`, que é o formato exigido).

---

## ▶️ Passo a passo

### Parte 1 — Preencher e gerar

1. **Abra a ferramenta:** dê **duplo clique** em `gerador-agenda.html`. Ela abre no seu navegador.
   (Não precisa de internet nem de instalar nada para esta parte.)

2. **Preencha os campos:**
   - **Título** — o nome que aparece no convite (ex.: `Aula Skills and Go`).
   - **Link da reunião (Teams)** — o link de entrar na sala. Ele vai dentro da descrição do evento,
     então a pessoa clica e entra na hora da aula.
   - **Mensagem / descrição** — o texto de boas-vindas que aparece no convite.
   - **Horário — início / fim** — ex.: `19:00` às `22:00`.
   - **Fuso (UTC)** — para o Brasil, deixe `-03:00 (Brasília)`.

3. **Adicione as datas:** escolha uma data no seletor e clique em **+ Adicionar**.
   Repita para cada dia. Para remover uma data, clique no **✕** ao lado dela.
   *Todas as datas entram no mesmo calendário, no mesmo horário.*

4. Clique em **⚙️ Gerar agenda**. Uma nova seção aparece abaixo, com 3 partes.

5. Na seção **1️⃣ Baixe o arquivo**, clique em **⬇️ Baixar aulas.ics**.
   Guarde esse arquivo (geralmente vai para a pasta *Downloads*).

---

### Parte 2 — Publicar no GitHub (só na primeira vez)

> Faça isto **uma vez**. Depois, para trocar as datas, você só substitui o arquivo (ver "Atualizar datas").

6. **Informe seu usuário e repositório** na seção 2 da ferramenta:
   - **Seu usuário do GitHub** — ex.: `guilhermeonrails`.
   - **Nome do repositório** — ex.: `aulas-cal`.

   > Ao digitar, o passo a passo na tela **e os links do Google/Teams se atualizam sozinhos**
   > com esses valores.

7. Entre em **[github.com](https://github.com/login)** e faça login. Se não tem conta, crie — é gratuito.

8. Clique no botão **+** (canto superior direito) → **New repository**.

9. Em **Repository name**, digite o mesmo nome que você colocou na ferramenta (ex.: `aulas-cal`).
   Marque **Public** e a opção **Add a README file**. Clique em **Create repository**.

10. Dentro do repositório, clique em **Add file** → **Upload files**.
    Arraste o arquivo **`aulas.ics`** que você baixou no passo 5.

11. Clique em **Commit changes** (botão verde) para salvar.

12. Vá na aba **Settings** do repositório → no menu da esquerda, clique em **Pages**.

13. Em **Branch**, selecione **`main`** e a pasta **`/ (root)`**. Clique em **Save**.

14. **Espere cerca de 1 minuto.** O arquivo ficará disponível em:
    ```
    https://SEU-USUARIO.github.io/SEU-REPO/aulas.ics
    ```
    (A própria ferramenta mostra o endereço exato e um link "o link do arquivo" para você conferir.)

15. **Confira:** abra esse endereço no navegador. Se ele baixar ou mostrar o conteúdo do calendário,
    está tudo certo. ✅

---

### Parte 3 — Copiar e enviar os links

16. Na seção **3️⃣ Copie os links**:
    - 🟦 **Link da Agenda no Google** → botão **Copiar**.
    - 🟪 **Link da Agenda no Teams** → botão **Copiar**.

17. Cole o link onde quiser (WhatsApp, e-mail, etc.) e envie para as pessoas.
    - **Google:** ao clicar, o Google pergunta se quer *adicionar o calendário* — é só confirmar.
    - **Teams/Outlook:** ao clicar, abre a tela de *adicionar calendário* — é só confirmar.

    Em ambos, **todas as datas** aparecem de uma vez.

---

## 🔄 Atualizar as datas depois

Não precisa criar repositório de novo nem mexer nos links:

1. Abra `gerador-agenda.html`, ajuste as datas e clique em **Gerar agenda**.
2. Baixe o novo `aulas.ics`.
3. No GitHub, no mesmo repositório: **Add file → Upload files** → arraste o novo `aulas.ics`
   (mesmo nome, ele substitui) → **Commit changes**.
4. Pronto. **Os links do Google e do Teams continuam os mesmos** — quem já assinou recebe a atualização.

---

## ❓ Problemas comuns

| Sintoma | Causa provável | Solução |
|---|---|---|
| O link do arquivo (`.../aulas.ics`) dá **404** | O Pages ainda não publicou | Espere mais 1–2 minutos e recarregue. |
| O Google diz que **não consegue importar** | O endereço está errado ou o repositório é privado | Confira usuário/repo e deixe o repositório **Public**. |
| As datas aparecem em **horário errado** | Fuso incorreto | Gere de novo com o fuso certo (Brasil = `-03:00`). |
| Mudei a data mas o convite **não atualizou** | O Google/Teams sincroniza periodicamente | Pode levar alguns minutos/horas para atualizar sozinho. |

---

## ℹ️ Observações

- A agenda assinada por link é **somente leitura** para quem recebe (comportamento normal de
  calendário por URL, tanto no Google quanto no Teams).
- O repositório precisa ser **público** para o Google/Teams conseguirem ler o arquivo.
- Tudo na ferramenta roda **no seu navegador** — nenhum dado é enviado para nenhum servidor.
