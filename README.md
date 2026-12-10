# 🎩🔵 Windows 11 Theme — Fedora Dark Blue

<p align="center">
  <img src="assets/01-dark-blue.png" alt="Fedora Dark Blue Wallpaper Preview" width="100%" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/OS-Windows%2011-0078D6?style=for-the-badge&logo=windows11&logoColor=white" alt="Windows 11" />
  <img src="https://img.shields.io/badge/Inspiration-Fedora%20Linux-51A2DA?style=for-the-badge&logo=fedora&logoColor=white" alt="Fedora Inspired" />
  <img src="https://img.shields.io/badge/Shell-PowerShell%20WinRT-5391FE?style=for-the-badge&logo=powershell&logoColor=white" alt="PowerShell" />
  <img src="https://img.shields.io/badge/License-Check%20LICENSE-1F2937?style=for-the-badge" alt="License" />
</p>

Pacote completo de personalização para **Windows 11** inspirado na estética sóbria e elegante do **Fedora Dark Blue**. Combina o pacote nativo de tema da área de trabalho (`.deskthemepack`), um papel de parede em tons profundos de azul e um script PowerShell automatizado via APIs **WinRT** para aplicar a mesma identidade visual na **tela de bloqueio**.

---

## 📦 O que está incluído

| Arquivo | Descrição |
| :--- | :--- |
| [`assets/fedora-dark-blue.deskthemepack`](assets/fedora-dark-blue.deskthemepack) | Pacote oficial de tema do Windows 11 para aplicar o visual da área de trabalho com um clique. |
| [`assets/01-dark-blue.png`](assets/01-dark-blue.png) | Wallpaper em alta definição utilizado como plano de fundo e na tela de bloqueio. |
| [`script/tela-bloqueio.ps1`](script/tela-bloqueio.ps1) | Script PowerShell que utiliza `Windows.System.UserProfile.LockScreen` para configurar a tela de bloqueio de forma nativa. |
| [`LICENSE`](LICENSE) | Termos de uso e distribuição do repositório. |

---

## 📂 Estrutura do Repositório

```text
w11-theme-fedora-dark-blue/
├── assets/
│   ├── 01-dark-blue.png
│   └── fedora-dark-blue.deskthemepack
├── script/
│   └── tela-bloqueio.ps1
├── LICENSE
└── README.md
```

---

## 🚀 Como Instalar e Aplicar

### 1. Clonar o repositório
```bash
git clone https://github.com/danhpaiva/w11-theme-fedora-dark-blue.git
cd w11-theme-fedora-dark-blue
```

### 2. Aplicar o Tema da Área de Trabalho (`.deskthemepack`)
1. Acesse a pasta `assets/`.
2. Dê um **duplo clique** em `fedora-dark-blue.deskthemepack`.
3. O Windows 11 aplicará automaticamente o papel de parede e as preferências visuais do pacote.

### 3. Aplicar a Tela de Bloqueio via PowerShell
Como pacotes `.deskthemepack` não alteram a tela de bloqueio por padrão no Windows 11, execute o script da pasta `script/` a partir da raiz do repositório:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\script\tela-bloqueio.ps1
```

~~~
powershell -NoProfile -ExecutionPolicy Bypass -File .\tela-bloqueio.ps1
~~~

> **Dica:** Pressione **`Win + L`** logo após executar o comando para bloquear a sessão e conferir o resultado na hora.

---

## ⚙️ Observações Técnicas

- **Caminho da imagem no script:** Certifique-se de que a variável `$ImagePath` dentro de `script/tela-bloqueio.ps1` aponta para `assets/01-dark-blue.png` (preferencialmente utilizando caminho relativo com `$PSScriptRoot` para funcionar em qualquer pasta).
- **Contexto de execução:** O script deve ser executado na sessão do próprio usuário atual (não como conta `SYSTEM`), pois a API `LockScreen` atua sobre o perfil ativo.
- **Políticas corporativas (MDM / GPO):** Em computadores gerenciados por políticas de grupo que restringem a personalização da tela de bloqueio, o Windows poderá bloquear a alteração.

---

## 📄 Licença

Este projeto está sob os termos descritos no arquivo [`LICENSE`](LICENSE).  
Criado e mantido por [@danhpaiva](https://github.com/danhpaiva).
