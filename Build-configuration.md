## Package settings
<details>
<summary>[package] : basic information</summary>

> name       : string -> name of the project and final binary <br />
> standard   : string -> language standard used <br />
> build_type : string -> build instructions ("exec" | "dll" | "plugin" | "wasm"); default "exec" <br />
> version    : string -> project version; default "0" <br />

</details>

## Build
<details>
<summary>[build] : use for files</summary>

> build_dr   : bool         -> build both debug and release intances        <br />
> output_name: string       -> filename for the binary output               <br />
> profile    : string       -> mode to build in ("debug" | "release")       <br />
> extra      : string       -> extra compilation flags                      <br />
> ignore     : list[string] -> file extensions to ignore during compilation <br />
> run_before : list[string] -> commands to run before compilation           <br />
> run_after  : list[string] -> commands to run after compilation            <br />

</details>

<details>
<summary>[build.local] : use from local files</summary>

> sources     : list[string] -> directories including ***only*** source files <br />
> includes    : list[string] -> directories to include in compilation         <br />
> os_includes : list[string] -> includes "dir/{OS}"                           <br />
> dlls_dir    : list[string] -> directories containing files compiled as DLLs <br />
> wasms_dir   : list[string] -> directories containing files compiled to wasm <br />

</details>

<details>
<summary>[build.global] : use from global files or other</summary>

> compiler      : string       -> what compiler to use        <br />
> wasm_compiler : string       -> compiler used for wasm com  <br />
> libraries     : list[string] -> libraries used              <br />
> dependencies  : list[string] -> global includes to use      <br />

</details>

<details>
<summary>[build.features] : features included in project</summary>

> command_line : bool -> open command line window <br />

</details>

</details>

<details>
<summary>[profile.debug] : use only in debug</summary>

> add      : string       -> add to build command                          <br />
> sources  : list[string] -> directories including ***only*** source files <br />
> includes : list[string] -> directories to include in compilation         <br />

</details>

<details>
<summary>[profile.release] : use only in release</summary>

> add      : string       -> add to build command                          <br />
> sources  : list[string] -> directories including ***only*** source files <br />
> includes : list[string] -> directories to include in compilation         <br />

</details>

<details>
<summary>[zig.build] : support for zig compiler features</summary>

> architectures : list[string] -> architectures to compile sepparately <br />
> systems       : list[string] -> systems to compile sepparately       <br />

</details>