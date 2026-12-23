# Changelog

What changed in old_python_flask_mongodb_boilerplate, newest first. It has no releases, tags or version numbers, so changes are grouped by month.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## 2026-11

### Changed

- Docs: README rewritten in plain English, with a new share and support footer and a "You might also like" row of other apps.

## 2026-09

### Added

- Docs: a Sponsor button (Buy Me a Coffee) and a clearer README.

## 2022-04

### Changed

- The home page greets with the app name, set with a new `APP_NAME` setting.
- The production server connects to the database from `DATABASE_URL`.
- `.env.example` lists every setting, including `TOKEN_VALIDITY` and `APP_NAME`.

## 2022-03

### Added

- JWT login and a logout that really works: logged-out tokens are saved as blocked and refused after that.
- A production setting and a README with setup steps.

### Changed

- Every setting has a default, so the app starts without a full `.env` file.
- One response helper (`utils/responder.py`), so every endpoint answers in the same shape.
- Models renamed to `UserModel` and `BlockedTokenModel`, and the unused sessions model removed.
- Updated dependencies.

### Fixed

- Logger arguments.

## 2022-02

### Added

- First version: a Python 3 API starter with Flask and MongoDB (MongoEngine), served by Waitress, with a logger, a users controller and service, and hot reload while developing.
- Docker and docker-compose files.
- Signing JWT tokens, with settings read from a `.env` file.
