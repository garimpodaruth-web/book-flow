# Book Flow v1.0

Buscador estático de livros e estante local em português.

## Publicar
Settings > Pages > Deploy from a branch > main > / (root) > Save.

## Fontes
- Gutendex / Project Gutenberg (domínio público, conferir legislação local).
- Google Books (acesso integral gratuito sinalizado pela API, ou prévia).
- Open Library (catálogo e indicação de empréstimo, sujeito à disponibilidade).
- Links de pesquisa direcionada a SciELO Livros, DOAB, OAPEN, OpenStax e Biblioteca Nacional.

As APIs podem limitar ou bloquear consultas. Clássicos iniciais usam links oficiais. Nenhum arquivo protegido é redistribuído.

## Privacidade e limites
O código é público; arquivos importados ficam no IndexedDB do navegador e a estante no localStorage. Não há autenticação nem sincronização. Não use um dispositivo compartilhado para arquivos sensíveis. Limpar dados do navegador pode remover os arquivos. Não publique livros pessoais nem chaves de API no GitHub. As consultas são enviadas às respectivas fontes.

PDF e TXT podem ser abertos localmente (PDF depende do navegador); EPUB, MOBI e AZW3 são importáveis e exportáveis para leitores compatíveis. A estante salva links, não baixa automaticamente arquivos de terceiros. A lista de procurados permite repetir pesquisas manualmente.

Próximas etapas: autenticação com restrição ao usuário autorizado, banco privado, Gemini em backend seguro, leitor EPUB e testes no navegador.
