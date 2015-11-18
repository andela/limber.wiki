# Welcome to the `autoenv` wiki!

* Whenever a user `cd`'s into a `directory` containing a `.env` file, `autoenv` will run the commands in that file (if any).
* For the purposes of this project, the `.env` file should contain an export of the `DATABASE_URL` environment variable at the very least.
* The `DATABASE_URL` environment variable should be set as follows (__there is no space at the equals sign__)

   * `export DATABASE_URL=<DATABASE_VENDOR>://<DATABASE_USER>:<PASSWORD>@<DATABASE_HOST>:<DATABASE_PORT>/<DATABASE_NAME>`

* Find the instructions for `autoenv` installation [here](https://github.com/kennethreitz/autoenv). Select the `brew` option for best results on __Mac OS__.
* After installation, restart your computer for the installation to take effect.