# diff_coadd

`diff_coadd` is a software package for the LSST (Rubin Observatory) Data Management ecosystem. It provides pipeline tasks and configurations for generating difference coadds.

## Overview

This package specializes the standard Data Release Production (DRP) pipeline to support the creation of "difference warps" and their assembly into coadded images. It is designed to work within the LSST `drp_pipe` framework.

## Components

The package primarily consists of the following Python tasks:

*   **`MakeDifferenceWarpTask`** (`diff_coadd.make_difference_warp`):
    *   Responsible for creating warped images intended for difference imaging analysis.
    *   Configurable noise realizations.

*   **`AssembleCoaddTask`** (`diff_coadd.assemble_coadd`):
    *   Assembles the individual warps into a final coadded image.
    *   Specialized for difference coadds (setting `warpType: difference`).

## Pipeline Configuration

The package includes a pipeline definition for `LSSTCam` in `pipelines/LSSTCam/pipe.yaml`. This configuration:
*   Imports the base DRP ingredients.
*   Excludes certain standard analysis steps.
*   Configures `makeDifferenceWarp` and `assembleDifferenceCoadd` to use the tasks provided by this package.

## Dependencies

This package is built using the LSST EUPS (Extended Unix Product System).
Dependencies listed in `ups/diff_coadd.table` include:
*   `drp_tasks`
*   `drp_pipe`

## Usage

This package is typically used as part of a larger LSST pipeline processing run, invoked via the `pipetask` command line tool, referencing the pipeline definition in `pipelines/LSSTCam/pipe.yaml`.
