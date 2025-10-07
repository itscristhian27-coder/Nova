(* EBNF inicial para NOVA - spec/ebnf.md *)

<program>        ::= { <top_decl> } ;
<top_decl>       ::= <manifest_decl> | <app_decl> | <func_decl> | <import_decl> ;

<manifest_decl>  ::= 'manifest' '{' { <manifest_entry> } '}' ;
<manifest_entry> ::= 'project' ':' <string> ';'
                   | 'version' ':' <version> ';'
                   | 'assets'  ':' '[' { <string> {',' <string>} ] ']' ';' ;

<import_decl>    ::= 'import' <string> ';' ;

<app_decl>       ::= 'nova_app' <string> '{' { <page_decl> | <func_decl> } '}' ;
<page_decl>      ::= 'nova_page' <identifier> '{' { <widget_decl> } '}' ;
<func_decl>      ::= 'nova_action' <identifier> '(' [ <param_list> ] ')' '{' { <statement> } '}' ;

<widget_decl>    ::= <identifier> [ '(' <prop_list> ')' ] ';' ;
<prop_list>      ::= <prop> { ',' <prop> } ;
<prop>           ::= <identifier> ':' <expr> ;

<statement>      ::= <var_decl> | <expr_stmt> | <return_stmt> ;
<var_decl>       ::= 'let' <identifier> ':' <type> '=' <expr> ';' ;
<expr_stmt>      ::= <expr> ';' ;
<return_stmt>    ::= 'return' <expr> ';' ;

<expr>           ::= <string> | <number> | <identifier> | <call_expr> ;
<call_expr>      ::= <identifier> '(' [ <expr> { ',' <expr> } ] ')' ;

<identifier>     ::= letter { letter | digit | '_' } ;
<string>         ::= '\"' { anychar } '\"' ;
<number>         ::= digit { digit } ;
<version>        ::= digit { digit } '.' digit { digit } ;
