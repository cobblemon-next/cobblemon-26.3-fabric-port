# Cobblemon Next: instalar Asymmetric Battles e Raid Dens

Guia para as versões **experimentais Fabric do Minecraft 26.3**, em cliente e servidor dedicado. Os ports são comunitários e não oficiais. Faça backup do mundo antes de atualizar e teste primeiro em uma instalação separada.

## O que instalar

O Asymmetric Battles fornece recursos de batalha; sozinho, ele não adiciona raids. O Raid Dens precisa dele e do Cobblemon Next. A instalação abaixo parte do conjunto mínimo testado, não de qualquer versão com o mesmo nome.

| Componente | Versão para esta combinação |
| --- | --- |
| Minecraft Java | 26.3 |
| Java | 25 |
| Fabric Loader | 0.19.5 ou superior compatível |
| Cobblemon Next | 1.8.4 + 26.3, release dev.2 |
| Fabric API | 0.162.0 + 26.3 ou superior compatível |
| Fabric Language Kotlin | 1.14.1 + Kotlin 2.4.20 ou superior compatível |
| GeckoLib | 5.5.7 ou superior compatível com Fabric 26.3 |
| Asymmetric Battles Next | 1.5.1 + 1.8.4 + 26.3 dev.2 |
| Raid Dens Next | 0.14.4 + 1.8.4 + 26.3 dev.5 |

Os mínimos do Raid Dens vêm do `fabric.mod.json` do JAR dev.5. Uma versão numericamente maior não garante compatibilidade: escolha sempre arquivos para **Fabric e Minecraft 26.3**. Mega Showdown, CobbleDollars, RCT API e Jade são opcionais; suas combinações não estão todas validadas.

## Downloads

1. [Cobblemon Next — release dev.2](https://github.com/cobblemon-next/cobblemon-26.3-fabric-port/releases/tag/cobblemon-1.8.4-26.3-dev.2).
2. [Asymmetric Battles Next — release dev.2](https://github.com/cobblemon-next/asymmetric-battles-26.3-port/releases/tag/asymmetric-1.5.1-26.3-dev.2).
3. [Raid Dens Next — release dev.5](https://github.com/cobblemon-next/cobblemon-raiddens-26.3-fabric-port/releases/tag/raiddens-0.14.4-26.3-dev.5).
4. [Fabric API](https://www.curseforge.com/minecraft/mc-mods/fabric-api), [Fabric Language Kotlin](https://www.curseforge.com/minecraft/mc-mods/fabric-language-kotlin) e [GeckoLib](https://www.curseforge.com/minecraft/mc-mods/geckolib): selecione os arquivos compatíveis com Fabric 26.3 e os mínimos acima.

As páginas do [Asymmetric Battles no Modrinth](https://modrinth.com/mod/asymmetric-battles-next-unofficial) e do [Raid Dens no Modrinth](https://modrinth.com/mod/raid-dens-next-unofficial), assim como as páginas no [CurseForge do Asymmetric](https://www.curseforge.com/minecraft/mc-mods/asymmetric-battles-next-unofficial) e do [Raid Dens](https://www.curseforge.com/minecraft/mc-mods/raid-dens-next-unofficial), estavam em análise em 26/12/2026 e podem não estar acessíveis publicamente. A instalação automática de dependências próprias ainda não foi confirmada; confira a lista de arquivos manualmente. No CurseForge, a interface informa que arquivos alpha são acessados pela página do projeto, e não exibidos no aplicativo.

## Cliente: FreeSM ou outro launcher

1. Importe o Cobblemon Next Minimal compatível, se disponível, **ou** crie uma instância Fabric 26.3 usando Java 25. O pacote mínimo identificado como `dev.2-minimal.1` já lista Cobblemon dev.2 e Fabric API 0.162.0; não adicione outra cópia desses mesmos mods.
2. Com o jogo fechado, abra a pasta `mods` da instância. Se partiu de uma instância vazia, coloque nela o JAR do Cobblemon Next e o Fabric API compatível.
3. O JAR Cobblemon Next dev.2 já incorpora Fabric Language Kotlin 1.14.1 + Kotlin 2.4.20; não é necessário acrescentar outra cópia desse componente para esta combinação. Acrescente GeckoLib compatível e, em seguida, os JARs do Asymmetric Battles Next e do Raid Dens Next indicados acima. A ordem de cópia não altera o carregamento; ela ajuda a conferir o conjunto.
4. Confira que há apenas uma versão de cada mod na pasta. Abra o jogo e crie um mundo descartável para testar. Uma falha de dependência na inicialização deve ser resolvida conferindo o mod e a versão indicados na mensagem.

## Servidor dedicado

1. Faça backup e desligue o servidor. Prepare Minecraft 26.3 com Fabric Loader compatível e Java 25.
2. Instale na pasta `mods` do servidor as mesmas builds dos ports usadas no cliente: Cobblemon Next, Fabric API, GeckoLib, Asymmetric Battles Next e Raid Dens Next. O Fabric Language Kotlin exigido já vem incorporado no JAR Cobblemon Next dev.2 desta combinação.
3. Remova somente versões duplicadas depois de identificá-las; não substitua por builds Fabric/NeoForge ou para outra versão do Minecraft. Reinicie o servidor e verifique o log de inicialização.
4. Entre com cliente configurado com o mesmo conjunto, localize um cristal e faça um teste em mundo descartável. Início de raid e testes automatizados em servidor foram exercitados, mas **multiplayer autenticado com duas pessoas e vitória com todas as recompensas ainda não estão validados de ponta a ponta**.

## Identificação dos arquivos

As releases fornecem estes JARs. SHA-256 serve para conferir se o download corresponde ao arquivo identificado, não para comprovar seu funcionamento em todas as combinações.

```text
asymmetricbattles-fabric-1.5.1+1.8.4+26.3-dev.2.jar
be3fedf5a2c4ee92328a888a542c4b7acd6bb4d52b25d7c5259c69200d374ec0

cobblemonraiddens-fabric-0.14.4+1.8.4+26.3-dev.5.jar
f1254e3ce3eef52c4b9ec0c50aa00805e4505ed9cfedeefb27f46b78c0ac22d8
```

No PowerShell, execute `Get-FileHash -Algorithm SHA256 "caminho\para\arquivo.jar"` e compare o resultado.

Os mods originais [Asymmetric Battles API](https://github.com/necro50n3/asymmetric-battles-api) e [Cobblemon Raid Dens](https://github.com/necro50n3/cobblemon-raiddens) são de necro50n3 e colaboradores, sob licença MIT. Os links originais dão crédito; não significam que suas versões originais para outras versões do Minecraft funcionem em 26.3.
