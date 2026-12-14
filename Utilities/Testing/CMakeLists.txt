set(classes
    SpecialLineInfo.cpp
    TemporaryPath.cpp
)

set(headers 
    SpecialLineInfo.hpp
    TemporaryPath.hpp
    FileWithSpecialChars.hpp
)
vcov_module_add_module(Testing CLASSES ${classes} HEADERS ${headers})
vcov_module_add_dependencies(Testing
    DEPENDENCIES 
        Tools)