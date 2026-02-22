load("@rules_cc//cc:cc_binary.bzl", "cc_binary")

cc_binary(
    name = "hello-world",
    srcs = ["hello-world.cc"],
    copts = [
        "-std=c++23"
    ]
)

cc_test(
    name = "example-test",
    size = "small",
    srcs = ["example-test.cc"],
    copts = [
        "-std=c++23"
    ],
    deps = [
        "@googletest//:gtest",
        "@googletest//:gtest_main",
    ]
)
