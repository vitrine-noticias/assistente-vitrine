# find-skills (adaptado do vercel-labs/skills para o Muse da VITRINE)

Descobrir e instalar skills do ecossistema aberto de Agent Skills (skills.sh, da Vercel Labs).
Skill original: `vercel-labs/skills@find-skills` — a nº 1 do skills.sh (~4,9 mi de instalações em 24/12/2026).
Ele pediu em 26/12/2026 pra eu aprender esse sistema pra gente ir adaptando e melhorando a operação.

## O que é
- **Skill** = pacote de instruções (SKILL.md) que ensina o agente a fazer uma tarefa do jeito certo.
- **skills.sh** = o catálogo/ranking público dessas skills, ordenado por instalações.
- **Skills CLI** (`npx skills`) = a ferramenta de buscar e instalar. Node 24 + npx funcionam nesta VM (testado em 26/12/2026).

## Como buscar
1. Entender a necessidade: domínio + tarefa específica.
2. Olhar primeiro o ranking do skills.sh (o mais instalado costuma ser o testado).
3. Buscar: `npx -y skills find "<palavras-chave>"` (aceita `--owner <dono>`).
4. Antes de recomendar, conferir a qualidade:
   - Instalações: preferir 1.000+; desconfiar de menos de 100.
   - Fonte: donos oficiais (vercel-labs, anthropics, microsoft) valem mais que desconhecidos.
   - Estrelas do repositório no GitHub: menos de 100 = ceticismo.
   - Ler o SKILL.md inteiro da candidata antes de adotar (nunca instalar no escuro).
5. Apresentar a ele: nome, o que faz, instalações, fonte e link do skills.sh.

## Como instalar AQUI (Muse)
- O `npx skills add` instala nas pastas de agentes de código (Claude Code, Codex etc.). Aqui, a skill adotada vai pra `~/workspace/custom-skills/<nome>/SKILL.md`: baixar a pasta da skill do GitHub dela, conferir o conteúdo e adaptar caminhos/ferramentas pro nosso ambiente.
- **NUNCA instalar/adotar skill nova sem o OK explícito dele** (trava geral da operação).
- Se não existir skill pra tarefa: fazer direto com a capacidade atual e, se a tarefa repetir, criar a nossa com o modelo de custom skill.

## Prova de funcionamento (26/12/2026)
Busca `video editing` retornou, entre outras: heygen-com/hyperframes@media-use (1,9 mi), remotion-dev/skills@remotion-studio (620 mil), affaan-m/ecc@video-editing (24,8 mil) e social-media-skills/video-editing-skill (1,8 mil). Nenhuma instalada ainda — só com OK dele.
