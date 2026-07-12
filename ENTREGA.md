# Ejercicio Previo: Instalar SDD en un proyecto limpio

## Parte A - Repaso de los 3 Pilares

### *Micro-tarea:* **Función que detecte si un string es un palíndromo**
### *Pilar 1 — Herramienta:* 
- ¿Cuál eliges? **Claude** ¿Por qué esta y no otra?  **Elijo esta herramienta porque tengo intenciones de comenzar a usarla** 
### *Pilar 2 — Contexto:*
- ¿Qué información estás aportando? (lenguaje, framework, restricciones, ejemplos…) **Será en Java** ¿Hay algo del contexto que has decidido omitir conscientemente? **No**
### *Pilar 3 — Prompt:*
- ¿Cómo lo estructuras? (estilo, formato de salida, ejemplos…) **Prompt : Genera una función en Java que dado una palabra (string) devuelva un mensaje que diga "La palabra xxxxx es un palíndromo" o "La palabra xxxxx no es un palíndromo"**
- *Resultado:* ¿Funcionó a la primera o tuviste que iterar? Una mejora que harías si volvieras a hacerlo.
    **El resultado fue el siguiente, funcionó a la primera:**
    ```java
    public class Palindromo {
    
    public static String verificarPalindromo(String palabra) {
        String limpia = palabra.replaceAll("\\s+", "").toLowerCase();
        String invertida = new StringBuilder(limpia).reverse().toString();
        
        if (limpia.equals(invertida)) {
            return "La palabra " + palabra + " es un palíndromo";
        } else {
            return "La palabra " + palabra + " no es un palíndromo";
        }
    }

    public static void main(String[] args) {
        System.out.println(verificarPalindromo("reconocer"));
        System.out.println(verificarPalindromo("Java"));
        System.out.println(verificarPalindromo("Anita lava la tina"));
    }
    }

    ```

## Parte B - Instalación de OpenSpec en sandbox

### Paso 1 - Crea un proyecto sandbox \ Paso 2 - Instala la CLI de OpenSpec 

```bash
andredev@DELL-ANR:~$ mkdir openspec-sandbox
andredev@DELL-ANR:~$ cd openspec-sandbox/
andredev@DELL-ANR:~/openspec-sandbox$ npm install -g @fission-ai/openspec@latest

changed 79 packages in 14s

25 packages are looking for funding
  run `npm fund` for details
andredev@DELL-ANR:~/openspec-sandbox$ openspec --version
1.6.0
andredev@DELL-ANR:~/openspec-sandbox$
```

###  Paso 3 - Inicializa OpenSpec en el sandbox

```bash
andredev@DELL-ANR:~/openspec-sandbox$ openspec init
✔ Select tools to set up (31 available) Claude Code
▌ OpenSpec structure created
✔ Setup complete for Claude Code

OpenSpec Setup Complete

Created: Claude Code
6 skills and 6 commands in .claude/
Config: openspec/config.yaml (schema: spec-driven)

Getting started:
  Start your first change: /opsx:propose "your idea"

Learn more: https://github.com/Fission-AI/OpenSpec
Feedback:   https://github.com/Fission-AI/OpenSpec/issues

Restart your IDE for slash commands to take effect.

andredev@DELL-ANR:~/openspec-sandbox$ ls -la
total 16
drwxr-xr-x  4 andredev andredev 4096 Jul 11 20:41 .
drwxr-xr-x 20 andredev andredev 4096 Jul 11 20:35 ..
drwxr-xr-x  4 andredev andredev 4096 Jul 11 20:41 .claude
drwxr-xr-x  4 andredev andredev 4096 Jul 11 20:41 openspec
andredev@DELL-ANR:~/openspec-sandbox$
```


### Paso 4 - Exploración guiada

```bash
andredev@DELL-ANR:~/openspec-sandbox$ tree -a
.
├── .claude
│   ├── commands
│   │   └── opsx
│   │       ├── apply.md
│   │       ├── archive.md
│   │       ├── explore.md
│   │       ├── propose.md
│   │       ├── sync.md
│   │       └── update.md
│   └── skills
│       ├── openspec-apply-change
│       │   └── SKILL.md
│       ├── openspec-archive-change
│       │   └── SKILL.md
│       ├── openspec-explore
│       │   └── SKILL.md
│       ├── openspec-propose
│       │   └── SKILL.md
│       ├── openspec-sync-specs
│       │   └── SKILL.md
│       └── openspec-update-change
│           └── SKILL.md
└── openspec
    ├── changes
    │   └── archive
    ├── config.yaml
    └── specs

14 directories, 13 files
andredev@DELL-ANR:~/openspec-sandbox$
```


### Paso 5 - Registra 3 observaciones
- Me llama la atención cómo se van a ir integrándose las diferentes skills
- Que pasa si algo archivado se quiere volver a traer al flujo
- Me parece raro que no estén numeradas las fases