## [3.3.0](https://github.com/longwave-innovation-lab/terraform-aws-git-pipeline/compare/v3.2.0...v3.3.0) (2026-11-30)


### Features

* **ecr:** pipeline now can be deployed without ECR ([88f4705](https://github.com/longwave-innovation-lab/terraform-aws-git-pipeline/commit/88f4705ae9c33d458132bd84f78c25e698ba9a11))
* opt-in tag trigger ([8a6b2e2](https://github.com/longwave-innovation-lab/terraform-aws-git-pipeline/commit/8a6b2e2d63bebd42e38384ddab53ef26077a7c81))


### Bug Fixes

* changed default value for 'source_file_path_filters' closes [#16](https://github.com/longwave-innovation-lab/terraform-aws-git-pipeline/issues/16) ([998836d](https://github.com/longwave-innovation-lab/terraform-aws-git-pipeline/commit/998836df456bd746d6d7fbaf8bee84c39166ec60))

## [3.2.0](https://github.com/longwave-innovation-lab/terraform-aws-git-pipeline/compare/v3.1.1...v3.2.0) (2026-10-06)


### Features

* **codedeploy:** add opt-in CodeDeploy deploy stage ([3158bfe](https://github.com/longwave-innovation-lab/terraform-aws-git-pipeline/commit/3158bfe41a000d655e5d5208c4955fd7b7c77e15))

## [3.1.1](https://github.com/longwave-innovation-lab/terraform-aws-git-pipeline/compare/v3.1.0...v3.1.1) (2026-08-03)


### Bug Fixes

* changed default value for 'source_file_path_filters' closes [#16](https://github.com/longwave-innovation-lab/terraform-aws-git-pipeline/issues/16) ([aa33875](https://github.com/longwave-innovation-lab/terraform-aws-git-pipeline/commit/aa3387560ea24d1d1f7f88e21306b4eacf72839f))

## [3.1.0](https://github.com/longwave-innovation-lab/terraform-aws-git-pipeline/compare/v3.0.0...v3.1.0) (2026-07-30)


### Features

* **ecr:** pipeline now can be deployed without ECR ([e2daf3b](https://github.com/longwave-innovation-lab/terraform-aws-git-pipeline/commit/e2daf3b979f2cc8b521ab387389de7819efb2b9f))

## [3.0.0](https://github.com/longwave-innovation-lab/terraform-aws-git-pipeline/compare/v2.0.0...v3.0.0) (2026-05-14)


### ⚠ BREAKING CHANGES

* Codecommit filtering works, path are glob patterns, unit testing closes, changed name of path filter variable #11
* now codepipeline_type must be uppercase, defualt is V2

### Features

* Codecommit filtering works, path are glob patterns, unit testing closes, changed name of path filter variable [#11](https://github.com/longwave-innovation-lab/terraform-aws-git-pipeline/issues/11) ([cf63ea7](https://github.com/longwave-innovation-lab/terraform-aws-git-pipeline/commit/cf63ea75144d283b8398d5a668fa0658fc45d14b))
* codecommit path filter first draft [#11](https://github.com/longwave-innovation-lab/terraform-aws-git-pipeline/issues/11) ([457457c](https://github.com/longwave-innovation-lab/terraform-aws-git-pipeline/commit/457457c413741b1863926674bda99598bc819c2d))


### Bug Fixes

* **ci:** mdlint now wait for doctoc to run ([ea97bf9](https://github.com/longwave-innovation-lab/terraform-aws-git-pipeline/commit/ea97bf941e26ca687b683cd83c7fcdff7f631469))
* **lambda:** fixed notifier handler closes [#13](https://github.com/longwave-innovation-lab/terraform-aws-git-pipeline/issues/13) ([d6dbb99](https://github.com/longwave-innovation-lab/terraform-aws-git-pipeline/commit/d6dbb9901d4f1b557afe11bba3ed9cee2e38ce9c))
* more grammar changes ([3048483](https://github.com/longwave-innovation-lab/terraform-aws-git-pipeline/commit/30484831ff088f2186121e3bac1f49cbe77c1fac))
* now codepipeline_type must be uppercase, defualt is V2 ([c600362](https://github.com/longwave-innovation-lab/terraform-aws-git-pipeline/commit/c6003620f77afb89c509268bcd99468080f596b2))
* removed wrong condition on source stage that was overriding pr changes ([ab64db5](https://github.com/longwave-innovation-lab/terraform-aws-git-pipeline/commit/ab64db52702ac99f2c4b8bd2e712779b38c013bd))

