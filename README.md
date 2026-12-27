<h1 align="center">ft_boilerplate</h1>

<p align="center"><b><i>Scaffold a C project with a simple interactive shell script.</i></b></p>

<p align="center"><img src="docs/assets/demo.png" alt="Actual output of the compiled starter C file; the network-dependent generator was not run." width="760"></p>

*Actual output of the compiled starter C file; the network-dependent generator was not run. Terminal transcript rendered as PNG.*


## What it creates

```text
.
├── includes/
├── libraries/
│   └── libft/
├── sources/
│   └── main.c
├── Makefile
└── .gitignore
```

The script asks for a GitHub username, the name of your libft repository, and whether to clone using HTTPS or SSH. It then clones the library and downloads starter files.

## Run it

Clone the generator, then create a separate, empty destination directory. Run the script from that directory (not an existing project, because starter files may be overwritten).

```sh
git clone https://github.com/riceset/ft_boilerplate.git
mkdir my-c-project
cd my-c-project
bash ../ft_boilerplate/create.sh
```

Requires Bash, Git, curl, and access to the referenced GitHub repositories.

## Starter code

The repository includes the generated entry-point template in [files/main.c](files/main.c):

```c
#include <stdio.h>

int main(void)
{
	printf("Hello World!\n");
	return (0);
}
```

Verified locally by compiling that template directly:

```sh
cc -Wall -Wextra -Werror files/main.c -o demo
./demo
```

```text
Hello World!
```

The network-dependent generator itself was not exercised; the local template was compiled.

> [!NOTE]
> The script references a separate historical template repository. Check that those URLs still exist before relying on the generator.
