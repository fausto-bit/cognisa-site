# Cognisa Med

Site de documentação clínica do Dr. Fausto Azambuja Machado (geriatria e clínica médica, Belo Horizonte): formulários, escalas e materiais de orientação, organizados por **domínio clínico**.

Site estático (HTML/CSS/JS puro), sem build. Hospedagem: Vercel (framework "Other"), domínio `cognisa.med.br`.

## Estrutura

```
.
├── index.html                 → Home + painel (busca, 3 abas, seções por domínio)
├── cognisa-*.html             → formulários do paciente/cuidador
├── cognisa-medico-*.html      → formulários do médico
├── materiais/*.html, pdf/     → guias, checklists e roteiros
├── sobre.html, contato.html
├── painel/                    → área médica protegida por senha (login.html)
├── img/icones/<dominio>.png   → ícones dos domínios (dourado, 128 px)
├── img/og-cognisa.jpg         → imagem de compartilhamento
├── formularios.html, formularios-medico.html, materiais.html
│                              → páginas-ponte que redirecionam para /#paciente, /#medico, /#materiais
└── vercel.json                → rewrites de /materiais/:slug e redirecionamentos 301
```

## Painel (index.html)

- Todos os itens ficam no array `ITENS` do script; domínios em `DOMINIOS`.
- Campos: `aba` (`paciente` | `medico` | `materiais`), `dom`, `nome`, `sigla`, `desc`, `tags`, `href`, e `tipo` opcional (PDF, checklist, vídeo…).
- Domínios: `cognicao`, `mobilidade`, `nutricao`, `medicacao`, `cuidador`, `planejamento`, `outros`. O ícone é `img/icones/<chave>.png`.
- Hash na URL abre a aba: `/#paciente`, `/#medico`, `/#materiais`.
- Logo: defina `LOGO` no script quando a imagem existir.

## Páginas antigas

As páginas temáticas antigas continuam no repositório, mas `vercel.json` redireciona cada uma (com e sem `.html`) para a Home.

## Aviso legal

Todo o conteúdo é educativo e os formulários são ferramentas de apoio e triagem; não substituem avaliação médica presencial.
