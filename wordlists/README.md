# Wordlists do Laboratório

Estas são as wordlists **exatas utilizadas** no experimento de força bruta documentado no [README principal](../README.md).

| Arquivo | Usado em | Conteúdo |
|---|---|---|
| `users.txt` | Ataques FTP e DVWA | 4 usuários |
| `pass.txt` | Ataques FTP e DVWA | 4 senhas |
| `smb_users.txt` | Ataque SMB | 3 usuários (derivados da enumeração com `enum4linux`) |
| `senhas_spray.txt` | Ataque SMB | 4 senhas (password spray) |

> ⚠️ **Nota educacional:** listas minúsculas como estas já foram suficientes para comprometer os três serviços do laboratório em segundos — um argumento forte por políticas de senha robustas, bloqueio de contas e MFA. Em avaliações reais (sempre com autorização), utilizam-se listas maiores como `rockyou.txt` e regras de mutação (Hashcat/John).

> 🚫 **Não utilize** estas credenciais/listas contra sistemas que você não tem autorização explícita para testar.
