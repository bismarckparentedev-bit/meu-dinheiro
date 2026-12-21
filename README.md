# Meu Dinheiro

App de finanças pessoais que funciona no celular e no computador, sem servidor e sem conta. Os dados ficam só no aparelho.

## O que faz

- Registra rendas mensais ou avulsas.
- Registra gastos: assinaturas, custos fixos e gastos avulsos, por categoria.
- Mostra o saldo do mês, o quanto da renda está comprometida e a sobra mensal estimada.
- Metas de compra (geladeira, fogão...): calcula quanto guardar por mês até o prazo e acompanha os depósitos.
- Exporta e importa backup em JSON.
- Funciona offline e pode ser instalado como app (PWA).

## Como rodar

Não precisa instalar nada além de um servidor estático. Na pasta do projeto:

```
python -m http.server 8765
```

Abra `http://localhost:8765/index.html`. No Chrome do Android, abra o menu e escolha "Instalar app".

## Estrutura

- `index.html`: interface e lógica (HTML, CSS e JavaScript em um arquivo só)
- `sw.js`: cache para uso offline
- `manifest.json` e `icon-*.png`: dados da instalação como app

Os dados ficam no `localStorage` do navegador (chave `md`). Use *Mais → Exportar backup* de vez em quando.

Licença: [MIT](LICENSE).
