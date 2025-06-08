Currently used config settings

<details>
<summary>[package]</summary>

> name: string -> name of the project, used for building <br />
> std: string -> language standard used <br />
> build_type: string -> build project to what ("exec" | "dll" | "plugin" | "wasm") <br />

</details>

<details>
<summary>[build]</summary>

> compiler: string -> what compiler to use <br />
> libs: list[string] -> libraries used <br />
> debug_info: bool -> build with debug info <br />
> extra: string -> extra compilation flags <br />

</details>

<details>
<summary>[local]</summary>

> sources: list[string] -> directories including ***only*** source files <br />
> includes: list[string] -> directories to include in compilation <br />
> os_includes: list[string] -> includes "dir/{OS}" <br />
> dlls_dir: list[string] -> directories containing files to be compiled apart as DLLs <br />

</details>