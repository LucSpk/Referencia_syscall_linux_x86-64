# 📘 Referência de Syscalls — Linux x86-64 (Assembly)

---

## 1. File Descriptors (`unsigned int fd`)

| Nome | Valor | Descrição | Observações |
|---|---|---|---|
| `STDIN_FILENO` | `0` | Entrada padrão | Teclado |
| `STDOUT_FILENO` | `1` | Saída padrão | Terminal |
| `STDERR_FILENO` | `2` | Saída de erro | Terminal |
| `fd >= 3` | variável | Arquivos, sockets, pipes | Retornado por `open`, `socket`, etc |

> 📌 `fd` **nunca é negativo** em sucesso.

---

## 2. Flags de Abertura de Arquivo (`int flags` – syscall `open`)

| Nome | Valor (hex) | Valor (dec) | Descrição |
|---|---|---|---|
| `O_RDONLY` | `0x000` | 0 | Somente leitura |
| `O_WRONLY` | `0x001` | 1 | Somente escrita |
| `O_RDWR` | `0x002` | 2 | Leitura e escrita |
| `O_CREAT` | `0x040` | 64 | Cria arquivo se não existir |
| `O_EXCL` | `0x080` | 128 | Falha se arquivo existir |
| `O_TRUNC` | `0x200` | 512 | Zera o arquivo |
| `O_APPEND` | `0x400` | 1024 | Escreve sempre no final |
| `O_NONBLOCK` | `0x800` | 2048 | Modo não bloqueante |
| `O_SYNC` | `0x101000` | — | Escrita síncrona |

📌 Flags são **combinadas com OR (`|`)**.

---

## 3. Permissões de Arquivo (`umode_t mode`)

### Bits de permissão

| Classe | Leitura | Escrita | Execução |
|---|---|---|---|
| Dono | `0400` | `0200` | `0100` |
| Grupo | `0040` | `0020` | `0010` |
| Outros | `0004` | `0002` | `0001` |

### Permissões comuns

| Nome | Valor (octal) | Descrição |
|---|---|---|
| `rw-r--r--` | `0644` | Arquivo comum |
| `rwxr-xr-x` | `0755` | Executável |
| `rw-------` | `0600` | Privado |
| `rwx------` | `0700` | Executável privado |

📌 Usado **apenas com `O_CREAT`**.

---

## 4. Modos de Acesso (`int mode` – syscall `access`)

⚠️ **Não confundir com permissões de arquivo**

| Nome | Valor | Descrição |
|---|---|---|
| `F_OK` | `0` | Verifica existência |
| `X_OK` | `1` | Pode executar |
| `W_OK` | `2` | Pode escrever |
| `R_OK` | `4` | Pode ler |

---

## 5. Tipos de Tamanho (`size_t`)

| Tipo | Tamanho (x86-64) | Descrição |
|---|---|---|
| `size_t` | 64 bits | Quantidade de bytes |
| `ssize_t` | 64 bits (signed) | Retorno de leitura/escrita |

📌 Retornos negativos indicam erro.

---

## 6. Offsets de Arquivo (`off_t`, `loff_t`)

| Tipo | Bits | Uso |
|---|---|---|
| `off_t` | 64 | `lseek`, `mmap` |
| `loff_t` | 64 | `pread`, `pwrite` |

---

## 7. Flags de `lseek` (`whence`)

| Nome | Valor | Descrição |
|---|---|---|
| `SEEK_SET` | `0` | Início do arquivo |
| `SEEK_CUR` | `1` | Posição atual |
| `SEEK_END` | `2` | Final do arquivo |

---

## 8. Flags de Proteção de Memória (`mmap`, `mprotect`)

### Proteção (`prot`)

| Nome | Valor | Descrição |
|---|---|---|
| `PROT_READ` | `0x1` | Pode ler |
| `PROT_WRITE` | `0x2` | Pode escrever |
| `PROT_EXEC` | `0x4` | Pode executar |
| `PROT_NONE` | `0x0` | Sem acesso |

### Flags de Mapeamento (`flags`)

| Nome | Valor | Descrição |
|---|---|---|
| `MAP_PRIVATE` | `0x02` | Cópia privada |
| `MAP_SHARED` | `0x01` | Compartilhado |
| `MAP_ANONYMOUS` | `0x20` | Sem arquivo |

---

## 9. Retornos de Syscalls

| Valor em `RAX` | Significado |
|---|---|
| `>= 0` | Sucesso |
| `< 0` | Erro (`-errno`) |

### Erros comuns (`errno`)

| Código | Nome | Descrição |
|---|---|---|
| `2` | `ENOENT` | Arquivo não existe |
| `5` | `EIO` | Erro de I/O |
| `9` | `EBADF` | FD inválido |
| `13` | `EACCES` | Permissão negada |
| `22` | `EINVAL` | Argumento inválido |

---

## 10. Convenção de Registradores (x86-64)

| Função | Registrador |
|---|---|
| Número do syscall | `RAX` |
| Arg 1 | `RDI` |
| Arg 2 | `RSI` |
| Arg 3 | `RDX` |
| Arg 4 | `R10` |
| Arg 5 | `R8` |
| Arg 6 | `R9` |
| Retorno | `RAX` |

⚠️ `RCX` e `R11` são sobrescritos pelo `syscall`.

---

## 11. Syscalls Fundamentais

| Nome | Nº | Função |
|---|---|---|
| `read` | 0 | Ler dados |
| `write` | 1 | Escrever dados |
| `open` | 2 | Abrir arquivo |
| `close` | 3 | Fechar recurso |
| `lseek` | 8 | Mover cursor |
| `mmap` | 9 | Mapear memória |
| `exit` | 60 | Encerrar processo |
| `fork` | 57 | Criar processo |
| `execve` | 59 | Executar programa |

---

## 12. Valores Especiais

| Nome | Valor | Uso |
|---|---|---|
| `AT_FDCWD` | `-100` | Diretório atual (`openat`) |
| `NULL` | `0` | Ponteiro nulo |
| `EOF` | `-1` | Fim de arquivo (conceito libc) |

---