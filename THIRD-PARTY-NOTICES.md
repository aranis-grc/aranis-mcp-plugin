# Avisos de terceiros

Este repositório distribui o plugin `aranis-mcp` para o Codex em código-fonte. O
que ele entrega são só arquivos da própria Aranis:

- `.agents/plugins/marketplace.json` e `plugins/aranis-mcp/.codex-plugin/plugin.json`
  (manifestos do marketplace e do plugin);
- `plugins/aranis-mcp/.mcp.json` (o endereço do servidor MCP remoto da Aranis);
- `plugins/aranis-mcp/skills/aranis-risk/SKILL.md` (a skill, em texto).

Não há código executável nem dependência de terceiros (nenhum `package.json`,
lockfile ou biblioteca embutida). Por isso nenhum componente de terceiros é
distribuído com este plugin e não há texto de licença de terceiros a reproduzir.

Se o plugin passar a trazer dependências, este arquivo deve ser gerado pelo
`ci/third-party-notices.mjs` a partir da árvore de runtime, como nos demais
pacotes da Aranis (SCRUM-1059).
