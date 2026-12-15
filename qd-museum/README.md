# QD Museum

Museum ticketing and queue management web application. Project for *Software Architecture* at the University of L'Aquila (UnivAQ).

## About

The web application manages tickets and the related queues to enter the museum. It also includes a machine-learning part: visitors are simulated, and the data collected on art preferences depends on the position and time of the visitor near an artwork. The project was delivered as the final exam.

## Tech stack

- Laravel (PHP), Composer
- Python for the machine-learning script

## Getting started

### Prerequisites

- PHP and Composer
- Python

### Install

1. Run `composer install`.
2. Run `cp .env.example .env`.
3. Run `php artisan key:generate`.

### Run

1. Run `php artisan migrate`.
2. Run `php artisan serve` and open <http://localhost:8000>.
3. Run `UpdateRev.py`.

## Authors

- [Gianluca Rea](https://github.com/gianlucarea)
- [Daniele Fossemò](https://github.com/DanieleF198)
- [Fabio Capitanio](https://github.com/Capantonio)

## License

MIT, see [LICENSE](LICENSE).
