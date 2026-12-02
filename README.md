# Gerador de PPC para Cursos de Graduação

Este é um gerador de Projeto Pedagógico de Curso (PPC) para os cursos de graduação da Universidade Federal de Ciência e Inovação de Minas Gerais (UFCIMG), o antigo CEFET-MG. Ele atende a qualquer curso de graduação (engenharias, licenciaturas, bacharelados e cursos de tecnologia): o tipo de curso é informado pelo usuário na identificação ou vem do PPC importado.

A ideia deste gerador é que as coordenações de curso e os Núcleos Docentes Estruturantes produzam PPCs institucionais padronizados, todos no mesmo formato: o modelo da Instrução Normativa DIRGRAD nº 01/2023, com os mesmos quadros, carga horária dentro das normas, disciplinas equalizadas conforme as resoluções do Conselho de Graduação e referências em ABNT. A coordenação preenche o conteúdo, e o documento sai pronto, no padrão institucional.

## Como funciona

O gerador abre direto no navegador, sem instalar nada e sem login. Funciona nas versões atuais do Chrome, Edge, Firefox e Safari.

Ao abrir, ele começa em branco. Em **Novo**, você escolhe começar em branco, importar o PPC vigente do curso ou partir de um PPC existente. Depois, segue as etapas do menu lateral:

1. **Identificação e capa:** curso, campus, turno, vagas, integralização, dirigentes, comissão, NDE e colegiado.
2. **Textos do projeto:** as seções 1 a 7 do modelo da IN DIRGRAD nº 01/2023, com orientação em cada uma e contador de caracteres (máximo de 8.000 por seção).
3. **Competências do egresso:** as competências C1, C2… da DCN das engenharias. Um botão inclui as oito competências gerais do art. 4º da Resolução CNE/CES nº 2/2019.
4. **Eixos de conteúdos:** nome, objetivos, competências e ementa de cada eixo.
5. **Disciplinas:** eixo, período, horas-aula teóricas e práticas, área de formação da DCN, característica, competências, pré e correquisitos, ementa e bibliografia.
6. **Matriz curricular visual:** o curso em fluxograma, período a período, para avaliar e remanejar as disciplinas.
7. **Horário das aulas:** grade horária por período, com arrastar e soltar e suporte a turmas práticas em paralelo.
8. **Atividades e carga horária:** optativas, eletivas, atividades complementares, extensão, Projeto Final de Curso e estágio.
9. **Pessoal docente e NDE:** professores e composição do Núcleo Docente Estruturante.
10. **Infraestrutura:** prédios, laboratórios, salas e equipamentos, com importação de planilha `.xlsx`.
11. **Atribuições:** distribuição das atividades e pendências entre os membros da comissão e conferência automática de todo o projeto.
12. **Gerar documentos:** o PPC pronto em PDF ou .docx.

## Importar o PPC vigente e reestruturar

O botão **Importar PPC** (ou **Novo → Importar o PPC vigente do curso**) lê um PPC de graduação já pronto, em PDF ou Word (.docx), no formato da IN DIRGRAD nº 01/2023. O gerador aproveita:

- a ficha de identificação do curso;
- as comissões, o NDE, o colegiado e a lista de siglas;
- os textos de todas as seções;
- as competências do egresso;
- os eixos do Quadro 1, com objetivos, competências e ementas;
- as disciplinas do Quadro 2, com eixo, período, carga horária, característica, área de formação, competências, pré e correquisitos e ementa;
- a carga horária das atividades do Quadro 3;
- a bibliografia do Apêndice I.

Antes de usar, o gerador mostra um resumo do que leu. Depois, é só editar o que muda na reestruturação e gerar o PPC novo. O PPC lido fica guardado como **PPC anterior**, para referência. PDFs digitalizados (imagem) não têm texto para ler; nesse caso, use o .docx.

## Matriz curricular visual

A matriz mostra o curso como um fluxograma, no formato usado pelos colegiados: uma coluna por período, com a carga horária do semestre e a acumulada. Cada cartão traz o código da disciplina, a carga horária, o número sequencial e os pré e correquisitos.

- **Clique em um cartão** para ver todos os detalhes da disciplina num painel lateral e editá-la ali mesmo. As disciplinas equalizadas (🔒) aparecem só para leitura: nome, ementa, carga horária, pré e correquisitos e bibliografia seguem a resolução.
- **Arraste um cartão** para outro período (ou para as optativas) para remanejar. As cargas horárias se atualizam na hora.
- Ao passar o mouse, os pré-requisitos ficam em azul, os correquisitos em verde e as disciplinas que dependem dela em laranja. Conflitos aparecem em vermelho.
- Em **Atividades por período**, você indica onde entram as ações de extensão (AEx), as optativas, o estágio e o Projeto Final de Curso.
- Você escolhe as cores (por eixo, área de formação, característica ou natureza), a unidade (horas ou horas-aula) e como os pré-requisitos são indicados (número sequencial ou código).
- O quadro-resumo traz os componentes curriculares, a carga horária total e a data de aprovação pelo colegiado.
- **Imprimir / salvar em PDF** gera a matriz em folha A3 deitada.

## Trabalho em equipe (edição simultânea)

Vários professores podem trabalhar no mesmo PPC ao mesmo tempo. Cada alteração aparece para os outros em poucos segundos.

1. Ao abrir o gerador, entre com a sua **conta Google pessoal** (Gmail). O e-mail institucional não é usado. O gerador recebe só o nome e o e-mail.
2. Com o PPC aberto, clique em **Equipe → Compartilhar este PPC**. Ele passa a ficar guardado na nuvem.
3. Em **Equipe**, copie o **link do PPC** e envie aos colegas (por e-mail ou WhatsApp). Quem abre o link e entra com a conta Google passa a fazer parte da equipe e já cai no PPC. Não é preciso convidar um por um.
4. Em **Equipe**, você vê quem participa e quem está on-line, e pode **remover** alguém (a pessoa perde o acesso, mesmo tendo o link). No cabeçalho aparecem as iniciais de quem está on-line; no menu lateral e na lista de disciplinas, as iniciais mostram onde cada pessoa está editando.

As alterações são gravadas campo a campo. Duas pessoas editando campos diferentes não se atrapalham; se mudarem o mesmo campo ao mesmo tempo, vale a última alteração, e o gerador avisa quando há outra pessoa na mesma tela. **Salvar**, **Abrir** e **Gerar documentos** continuam funcionando normalmente, e **Salvar** é uma boa cópia de segurança.

A cópia do `index.html` aberta direto no computador funciona sem login (e sem a edição em equipe).

## Horário das aulas

A etapa **Horário das aulas** monta a proposta de horário período a período, com arrastar e soltar. Os dois primeiros horários (antes das 19h) são reservados às disciplinas optativas. Quando duas ou mais disciplinas práticas (laboratórios em paralelo, turmas T1 a T4) ficam no mesmo dia e horário, as colunas se alargam para caberem lado a lado, e todas as colunas daquele período ficam com a mesma largura, sem sobreposição. É possível alternar as cores (por disciplina ou por eixo), usar **Delete** para devolver cartões, **Ctrl+Z** / **Ctrl+Shift+Z** para desfazer/refazer e exportar a grade em `.xlsx`.

## Infraestrutura

A etapa **Infraestrutura** permite cadastrar prédios, laboratórios, salas de aula, sala de coordenação e listas de equipamentos, ou importar diretamente uma planilha `.xlsx` com uma aba por ambiente. Você decide se a seção entra ou não no PPC gerado e se os quadros de equipamentos devem ser exibidos.

## Atribuições dos Membros da Comissão

O PPC costuma ser escrito por uma comissão, e cada membro fica com uma parte. Na etapa **Atribuições**, sob o título **Atribuições dos Membros da Comissão**, ficam o quadro de acompanhamento e as raias (*swimlanes*) da equipe:

- O **presidente da comissão** distribui atividades aos membros cadastrados na comissão de elaboração pelo botão **+ Atribuir atividade**, arrastando itens diretamente para a raia de cada membro ou selecionando vários itens (**Marcar seção** / **Selecionar todas as pendências**) para atribuir de uma vez.
- Todos veem as atividades de todos, com a contagem de tempo e o atraso em relação ao prazo.
- O membro clica em **Resolvi** quando termina. A contagem não para nesse momento.
- Quando o presidente clica em **Confirmar resolução**, a atividade sai da contagem, e o tempo registrado é o contado **até o clique do membro**, e não até a confirmação.
- **Relatório de atividades (PDF):** cabeçalho do PPC, dados do curso e da comissão, totais, tempo médio e as atividades e tempos de cada professor.

## Relatoria (área restrita)

No cabeçalho do gerador, os relatores cadastrados pela Diretoria de Graduação veem o botão **Relatoria** após entrar com a conta Google. A Relatoria é um sistema independente do Gerador de PPC: a coordenação de curso não tem acesso a ela, e os dados ficam em banco separado.

O relator importa o PPC recebido (PDF, Word ou `.json`), o gerador confere o projeto contra as normas e disponibiliza as telas:

- **PPC em análise:** ficha de identificação, resumo de pendências e ajustes, e ações (gerar PDF, publicar no painel da equipe, encerrar análise).
- **Relatório de análise do PPC:** identificação do parecer (título, número, órgão, processo, interessado, data), relator(es), histórico, situação identificada (com texto sugerido automaticamente), voto e assinaturas.
- **Comparar versões:** diferenças entre a versão atual e a anterior, para reanálise.
- **Painel da Relatoria:** PPCs compartilhados entre os relatores, com situação e data de atualização.
- **Equipe da Câmara:** relatores cadastrados no Firebase e membros adicionais.

O parecer sai em PDF no modelo institucional. A análise pode ser salva como `.json` e publicada no painel compartilhado da Câmara.

## Marca do gerador no PPC

No fim do PPC gerado, de forma discreta, aparece uma linha pequena informando que o documento foi montado no gerador, com a versão, e um QR code que leva a https://tinyurl.com/23uuv864.

A **ficha de identificação** também traz um QR code maior, no rodapé da folha (acima do rodapé do documento), com o texto *DOCUMENTO GERADO ELETRONICAMENTE* ao lado — no modelo dos receituários médicos. O QR code aponta para o mesmo endereço e aparece na prévia em PDF e no PPC completo gerado em PDF e .docx.

## O que o gerador monta sozinho

A partir dos eixos, das disciplinas e das atividades, o gerador monta todos os quadros do modelo:

- **Quadro 1:** eixos de conteúdos e atividades, com o desdobramento em disciplinas e atividades;
- **Quadro 2:** apresentação de cada disciplina;
- **Quadro 3:** síntese da distribuição da carga horária, com os percentuais;
- **Quadro 4:** carga horária obrigatória por eixo;
- **Quadro 5:** disciplinas optativas;
- **Quadro 6:** disciplinas por período, com carga semestral e acumulada;
- **Quadro 7:** matriz curricular em fluxograma, numa folha deitada, no modelo da IN: cada disciplina num cartão com código, carga horária, número e pré e correquisitos, nas cores dos eixos, com as atividades (extensão, optativas, estágio e PFC) nos períodos indicados;
- **Quadro 8:** relação entre as competências do egresso e as disciplinas;
- **Apêndice I:** bibliografia por disciplina.

A numeração das disciplinas é automática, no formato da IN (01/1) ou no formato período.ordem/eixo (1.01/1). A carga horária em horas é calculada a partir das horas-aula de 50 minutos.

## Disciplinas equalizadas

Em **Disciplinas**, o botão **+ equalizada** abre o catálogo das disciplinas equalizadas das Resoluções CGRAD nº 05, 06, 07, 08, 09 e 14/2022 (Computação, Matemática, Física, Química e Humanidades e Ciências Sociais Aplicadas). Ao incluir uma disciplina, o gerador preenche a ementa, a carga horária, o período estimado e a bibliografia da Deliberação CGRAD nº 32/22 (campi Nova Suíça e Nova Gameleira), e liga os pré e correquisitos às disciplinas que já estão no projeto. Se a ementa ou a carga horária de uma equalizada for alterada, o gerador avisa.

## O que o gerador confere

Enquanto você preenche, o gerador confere o projeto contra a IN DIRGRAD nº 01/2023 e nº 02/2023, a Resolução CEPE nº 18/22, a DCN das engenharias e a Resolução CNE/CES nº 7/2018. Ele avisa, por exemplo, quando:

- a carga horária total não chega a 3.600 horas;
- a extensão não alcança 10% da carga horária total;
- o estágio tem menos de 160 horas;
- uma seção passa de 8.000 caracteres;
- uma disciplina não tem 3 títulos de bibliografia básica e 5 de complementar;
- um pré-requisito não está em período anterior;
- algum conteúdo básico obrigatório da DCN não aparece nas disciplinas;
- uma competência não é desenvolvida por nenhuma disciplina.

Cada aviso tem um atalho que leva direto ao campo a ser corrigido. A norma citada no aviso também é clicável: o gerador abre o documento (IN DIRGRAD, resolução do CGRAD ou deliberação) na página do trecho correspondente, com o trecho destacado em amarelo. As leis e resoluções federais abrem no site oficial.

O limite de 8.000 caracteres por seção vem do modelo de PPC da IN DIRGRAD nº 01/2023 (Anexo II), que indica "Máximo de caracteres: 8000" em cada seção. A própria IN diz que esse limite é sugerido, para manter o texto objetivo. Por isso, passar do limite gera um aviso, e não uma pendência.

## Recursos

- **Prévia do PPC:** mostra o documento sendo montado ao lado do formulário, atualizado enquanto você digita.
- **Normas e documentos:** reúne as Instruções Normativas DIRGRAD nº 01/2023, 02/2023 e 06/2026, as Resoluções CGRAD das disciplinas equalizadas (nº 05, 06, 07, 08, 09 e 14/2022), a Deliberação CGRAD nº 32/22 e os links da legislação.
- **Gerar documentos:** o PPC completo em PDF ou .docx, no padrão institucional (com cabeçalho, rodapé e a matriz em fluxograma numa folha deitada) ou no **Novo Layout** (proposta de visual moderno); a matriz curricular visual em PDF (folha A3, uma página); e o arquivo do projeto (.json).
- **Tutorial:** guia ilustrado, passo a passo, com todas as etapas; pode ser baixado em PDF.
- **Sobre este gerador:** este texto, com o passo a passo de uso.
- **Compartilhar o gerador de PPC:** copia o link https://tinyurl.com/23uuv864 para enviar a colegas.

## Onde ficam os dados

Tudo o que você digita fica salvo apenas no seu navegador. Nada é enviado para servidores, a não ser os PPCs que você compartilhar em **Equipe**, que ficam no Firebase com acesso restrito à equipe de cada PPC, e as análises da Relatoria, guardadas em banco separado (`relatorias-grad`). Por isso:

- para continuar em outro computador, ou passar o projeto a um colega, use **Salvar**. Ele gera um arquivo no seu computador, que depois pode ser aberto em **Abrir**;
- se você limpar os dados do navegador, o rascunho se perde, então salve o projeto com frequência;
- ao reabrir o gerador, ele começa em branco e oferece **Continuar rascunho** caso haja trabalho anterior salvo naquele navegador.

## No celular

O gerador funciona também no celular e no tablet. Em telas pequenas, o menu de etapas fica no botão ☰, no alto à esquerda, e os formulários passam para uma coluna. As tabelas largas e a matriz rolam para o lado com o dedo. Como arrastar cartões não funciona bem na tela de toque, toque no cartão e escolha o período no painel. Para textos longos e para gerar o PPC final, o computador continua sendo mais confortável.

## Versão

A versão aparece no topo da tela, ao lado do título. Versão atual: **2.9 (02/12/2026)**. Se o navegador continuar mostrando uma versão antiga, recarregue a página (Ctrl+Shift+R no Windows, Cmd+Shift+R no Mac).

## Arquivos deste repositório

- **`index.html`**: o gerador completo, em um único arquivo. É o que o GitHub Pages publica.
- **`README.md`**: este texto.
- **`Tutorial-Gerador-PPC-Graduacao.pdf`**: o tutorial em PDF, baixado pelo botão do gerador.
- **`colab.json`**: a configuração da edição em equipe (criada a partir de `colab.exemplo.json`). Sem ele, o gerador funciona normalmente, só que sem a edição em equipe.
- **`firebase-regras.json`**: as regras de acesso que vão no Firebase.

O `index.html` também funciona sozinho: baixe o arquivo e abra com dois cliques, mesmo sem internet. Nesse caso, a edição em equipe e a Relatoria ficam desativadas (exigem Firebase).

## Sugestões e problemas

Sugestões, correções e relatos de problemas são bem-vindos. Abra uma *issue* aqui no GitHub ou envie um e-mail para alexandrefarias@cefetmg.br.

## Autoria

Desenvolvido pelo Prof. Alexandre Rodrigues Farias, do Departamento de Eletrônica e Biomédica, Campus Nova Gameleira, da UFCIMG. Sugestões e problemas, envie um e-mail para alexandrefarias@cefetmg.br.

LinkedIn: https://www.linkedin.com/in/alexandre-rodrigues-farias
