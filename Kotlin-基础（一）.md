# 1、kotlin中 ? 的用法
  ## （1）安全调用 ?.


``data class A(val b: B?)
data class B(val c:C?)
data class C(val d: Int)
······
println(a? .b? .c)``