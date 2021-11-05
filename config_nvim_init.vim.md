plug#begin('~/.vim/plugged')
Plug 'tpope/vim-fugitive'
Plug 'morhetz/gruvbox'
Plug 'git://git.wincent.com/command-t.git'
Plug 'rstacruz/sparkup', {'rtp': 'vim/'}
Plug 'scrooloose/nerdtree'
Plug 'bling/vim-airline'
Plug 'tpope/vim-abolish'
Plug 'Lokaltog/vim-easymotion'
Plug 'ronakg/quickr-cscope.vim'
Plug 'junegunn/fzf', { 'do': { -> fzf#install() } }
Plug 'vimwiki/vimwiki', { 'branch': 'dev' }
Plug 'plasticboy/vim-markdown'
Plug 'godlygeek/tabular'
Plug 'mhinz/vim-startify'
Plug 'SirVer/ultisnips'
Plug 'honza/vim-snippets'
" This is color Theme
Plug 'colepeters/spacemacs-theme.vim'
Plug 'sainnhe/gruvbox-material'
Plug 'phanviet/vim-monokai-pro'
Plug 'flazz/vim-colorschemes'
Plug 'chriskempson/base16-vim'
Plug 'gruvbox-community/gruvbox'
Plug 'nathanaelkane/vim-indent-guides'

"writing Tool
Plug 'junegunn/goyo.vim'
Plug 'junegunn/limelight.vim'
Plug 'reedes/vim-pencil'

" 플러그인 시스템 초기화
call plug#end()

" 이하 nvim 설정
set nocompatible
filetype plugin on
syntax on
set nu
set nocompatible                " vim-specific settings, non-vi-compatible
set backspace=indent,eol,start  " Allow backspace in insert mode
set number                      " Line numbers
set hidden                      " Allow hidden buffers
filetype plugin indent on       " Enable file type detection and do language-dependent indenting.
set history=100                 " Default = 8
nnoremap ; :
set tabstop=4                   " Default tabs are too big
set wrap                        " Turn on word wrapping
set linebreak                   " Only wrap at sensible places
set nolist                      " list disables linebreak
set textwidth=0                 " prevent Vim from automatically inserting line breaks
set wrapmargin=0
set formatoptions-=t            " Don't change wrapping on existing lines
set formatoptions+=l            " Black magic
set t_Co=256            " 256 colors, terrible for most themes, but best for Tomorrow-Night
colorscheme Tomorrow-Night
let g:indentLine_char = '┆'
let g:indentLine_color_term = 'lightblue'
let g:indentLine_color_gui = 'lightblue'
"nnoremap <space> za
"set foldmethod=marker
"set foldmarker={{{#}}} " 이것을 설정하면 자동으로 marker 삽입이 안됨.
"set foldmarker=\ ==,--\ --
"set fdc=3
"set foldcolumn=3
"set foldlevel=3
set foldenable          " enable folding
set foldlevelstart=10   " open most folds by default
set foldnestmax=10      " 10 nested fold max
nnoremap <space> za " space open/closes folds
set foldmethod=indent   " fold based on indent level<Paste>
let g:indent_guides_enable_on_vim_startup = 1
"로컬 리더 키 설정은 취향이니 각자 마음에 드는 키로 설정한다
let maplocalleader = "\\"
"1번 위키(공개용)와 2번 위키(개인용)
let g:vimwiki_list = [
    \{
    \   'path': '~/git',
    \   'ext' : '.md',
    \   'diary_rel_path': '.',
    \},
    \{
    \   'path': '~/wiki',
    \   'ext' : '.md',
    \   'diary_rel_path': '.',
    \},
\]
let g:vimwiki_global_ext = 0
" vimwiki의 conceallevel 을 끄는 쪽이 좋다
let g:vimwiki_conceallevel = 0


" Trigger configuration. You need to change this to something other than <tab> if you use one of the following:
" - https://github.com/Valloric/YouCompleteMe
" - https://github.com/nvim-lua/completion-nvim
let g:UltiSnipsExpandTrigger="<tab>"
g:UltiSnipsJumpForwardTrigger="<c-b>"
let g:UltiSnipsJumpBackwardTrigger="<c-z>"

" If you want :UltiSnipsEdit to split your window.
let g:UltiSnipsEditSplit="vertical"

" 자주 사용하는 vimwiki 명령어에 단축키를 취향대로 매핑해둔다
command! WikiIndex :VimwikiIndex
nmap <LocalLeader>ww <Plug>VimwikiIndex
nmap <LocalLeader>wi <Plug>VimwikiDiaryIndex
nmap <LocalLeader>w<LocalLeader>w <Plug>VimwikiMakeDiaryNote
nmap <LocalLeader>wt :VimwikiTable<CR>

" F4 키를 누르면 커서가 놓인 단어를 위키에서 검색한다.
nnoremap <F4> :execute "VWS /" . expand("<cword>") . "/" <Bar> :lopen<CR>

" Shift F4 키를 누르면 현재 문서를 링크한 모든 문서를 검색한다
nnoremap <S-F4> :execute "VWB" <Bar> :lopen<CR>
nmap <Leader>l <Plug>(Limelight)
xmap <Leader>l <Plug>(Limelight)
nnoremap <leader>nt :NERDTree<CR>
nnoremap <leader>t :VimwikiToggleListItem<CR>
autocmd! User GoyoEnter Limelight
autocmd! User GoyoLeave Limelight!
if exists('$TMUX')
   let &t_SI .= "\ePtmux;\e\e[=1c\e\\"
   let &t_EI .= "\ePtmux;\e\e[=2c\e\\"
else
   let &t_SI .= "\e[=1c"
   let &t_EI .= "\e[=2c"
endif
 =================end=======================
