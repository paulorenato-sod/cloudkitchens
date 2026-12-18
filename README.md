# CloudKitchens · Ferramentas de Inbound

Repositório das ferramentas interativas on-site da CloudKitchens, produzidas pela Search One Digital para captação e nutrição de leads no HubSpot.

Cada ferramenta é um arquivo HTML único, sem dependências externas e sem build, pronto para hospedar e incorporar no site.

## O que tem aqui

### `tools/market-match-finder/`
Ferramenta principal. Responde a pergunta "Where should your next kitchen open?". A pessoa escolhe conceito, público, faixa de investimento e alcance, e recebe um shortlist de mercados da CloudKitchens num mapa. Depois do cadastro de e-mail e telefone, destrava um brief técnico por mercado com clusters de demanda, leitura competitiva, o que a CloudKitchens oferece e o ritmo de operação.

### `tools/virtual-brand-builder/`
Protótipo alternativo. Monta uma pilha de marcas de delivery sobre uma cozinha e mostra a receita combinada estimada a partir dos dados que a pessoa digita.

### `planning/inbound-plan-q1-2026.html`
Deck do planejamento de inbound de Fevereiro, Março e Abril de 2026, com a cara da CloudKitchens.

## Como incorporar no site

As ferramentas são estáticas, então funcionam em qualquer hospedagem de arquivo, incluindo GitHub Pages, e entram no site por iframe.

```html
<iframe
  src="CAMINHO_PUBLICO/tools/market-match-finder/index.html"
  title="CloudKitchens Market Match Finder"
  loading="lazy"
  style="width:100%;border:0;min-height:1400px"
  referrerpolicy="no-referrer">
</iframe>
```

No HubSpot, basta colar esse iframe num módulo de embed na landing. Ajuste o `min-height` conforme a altura real da página.

### Captura de lead no HubSpot
No protótipo, o botão de unlock só revela o conteúdo, sem enviar nada. No build de produção, o Renan troca o bloco de unlock pelo formulário do HubSpot. O envio do formulário é o que gera o lead e libera o brief, mantendo a regra de valor primeiro e cadastro depois.

## Regra de dados

Nenhuma ferramenta inventa número. As projeções e os encaixes saem dos dados que a pessoa digita, do footprint real da CloudKitchens e dos frameworks que a própria empresa publica. Os números quantificados de demanda e concorrência ficam por conta da análise de mercado oficial da CloudKitchens, entregue na conversa de vendas. As contagens de unidades aparecem só onde foram confirmadas no site.

## Donos
- Paulo Renato, inbound, estrutura e estratégia
- Renan, Search One IT, build técnico e embed no site
