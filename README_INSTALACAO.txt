PROJETOS 120 — PWA v1.1

O QUE FOI PRESERVADO
- Mesmo design e conteúdo do Projetos 120 Mobile.
- Mesmo início do ciclo: 24/08/2026.
- Mesmas chaves de dados p120_*.
- Mesmo chat 120 AI e configuração Groq.
- Mesma progressão semanal, alimentação, jejum e registros.

PROTEÇÃO DE PROGRESSO
1. Dentro da engrenagem do chat há:
   - Exportar backup
   - Restaurar backup
   - Proteger dados
   - Instalar app
2. O backup NÃO inclui a chave da Groq.
3. Antes de trocar de celular, navegador ou endereço do app, exporte um backup.
4. Ao migrar do arquivo HTML antigo para uma versão PWA hospedada, o navegador
   pode considerar que são locais diferentes. Exporte o backup no sistema antigo
   e restaure no PWA.

INSTALAÇÃO COMO APP
Um PWA precisa ser servido por HTTPS. Abrir index.html diretamente em Arquivos
não habilita Service Worker/instalação completa.

Depois de publicar esta pasta em um endereço HTTPS:
- Android/Chrome: abra o site e use “Instalar app” na engrenagem ou no menu.
- iPhone/Safari: Compartilhar → Adicionar à Tela de Início.
- Depois da primeira carga, o painel principal funciona offline.
- O chat 120 AI continua precisando de internet.

ARQUIVOS PARA PUBLICAR
- index.html
- manifest.webmanifest
- sw.js
- pasta icons/

Esta pasta está pronta para GitHub Pages, Netlify, Cloudflare Pages, Vercel ou
qualquer hospedagem estática HTTPS.
