# Raqtify — Tennis, quantified.

Site institucional da **Raqtify**: construindo a infraestrutura de dados e inteligência para o tênis global.

> "Raqtify is building the data and intelligence infrastructure for global tennis."

## Visão geral

Landing page estática e responsiva construída sobre o template **Fasty v1.0**, com:

- **HTML/CSS/JS** puro (sem build tools)
- Galeria de fotos com **PhotoSwipe**
- Captura de e-mails via formulário integrado ao **Mailchimp** (PHP — `mailchimp/`)
- Animações e plugins via jQuery (arquivos compilados em `js/`)

## Estrutura

```
├── index.html            # Página principal
├── css/
│   ├── style.css         # Estilos do site
│   ├── plugins.css       # Estilos dos plugins
│   └── font/             # Fonte tipográfica customizada
├── js/
│   ├── fasty.js          # Script principal do template
│   ├── plugins.js        # Plugins jQuery (compilado)
│   ├── wave.js           # Ondas animadas (compilado)
│   └── *-uncompressed.js # Versões legíveis dos plugins
├── fonts/                # Ícones (Ionicons)
├── img/                  # Logos e favicon
├── photoswipe/           # Galeria de fotos
└── mailchimp/
    └── inc/MCAPI.class.php  # Cliente PHP da API do Mailchimp
```

## Como usar

Basta servir o diretório raiz com qualquer servidor estático, por exemplo:

```bash
# Python
python -m http.server 8000

# PHP (necessário apenas para o formulário do Mailchimp)
php -S localhost:8000
```

Depois acesse <http://localhost:8000>.

> **Atenção:** a API key do Mailchimp não deve ser versionada. Arquivos de configuração
> do tipo `mailchimp/config*.php` são ignorados pelo `.gitignore`.

## Deploy

O repositório remoto está configurado em:

```
https://github.com/raqtify/raqtify-website.git
```
