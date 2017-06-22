To add new source files, these steps have to be done:
1. Create `_decl.hpp` and `_def.hpp` files. See `MueLu_DemoFactory_decl.hpp` and `MueLu_DemoFactory_decl.hpp` for a model.
2. Add your class name to one of the `Utils/ClassLists/` classList files
3. Run `./gen_all.sh` in `Utils/ClassList/`. Note: Generated files must be checked-in to the repository.
4. Commit a minor modification to a cmake file to force reconfiguration when other developers update their copy of Trilinos
5. Execute `./gen_cppFiles.sh` in `stokhos/src/muelu/explicit_instantiation/` to generate the explicit instantiation files for Stokhos/Sacado
6. Add the `factoryName` to `muelu/src/Interface/MueLu_FactoryFactory_decl.hpp` to have it recognized in the xml files

Note: there's a (very simple and somewhat incomplete) helper script for generating a new class in MueLu located in `src/utils/genClass`.