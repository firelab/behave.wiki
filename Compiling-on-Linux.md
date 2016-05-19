Use the gcc option:
-std=c++11

This can be set in cmake-gui under the CMAKE_CXX_FLAGS.  C++11 is required for the std::vector operations such as cbegin(), etc.