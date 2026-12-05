# Pterodactyl SSO

Pterodactyl SSO lets another application, such as a billing panel or client area, log its users straight into a Pterodactyl Panel without asking for their panel password.

The package is installed on the Pterodactyl Panel. Your application asks the panel for a one-time login link for a panel user, then redirects the user to that link.

This package is an adaptation of the abandoned [WemX SSO](https://github.com/WemXPro/sso-pterodactyl) package, updated for Laravel 10 to 13 and maintained by BuiltByOtte.

## Requirements

- Pterodactyl Panel
- PHP 8.1 or higher
- Laravel 10 or higher

## Installation

Run these commands in the root of your Pterodactyl Panel:

```bash
composer config repositories.pterodactyl-sso vcs https://github.com/BuiltByOtte/Pterodactyl-SSO
composer require builtbyotte/pterodactyl-sso:^1.1
```

## Configuration

1. Publish the configuration file:

```bash
php artisan vendor:publish --tag=sso
```

2. Generate a secret key:

```bash
php artisan sso:generate
```

This writes `SSO_SECRET` to the panel's `.env` file and prints the key. Store the same key in the application that will send users to the panel. Keep it private: anyone with the key can log in as any panel user that is allowed to use SSO.

## Usage

1. From your application's server, send a GET request to `/sso` on the panel with the secret key and the panel user ID.
2. The panel returns a one-time redirect URL. Send the user to that URL.

```php
public function loginPanel()
{
    $response = Http::get('https://panel.example.com/sso', [
        'sso_secret' => config('services.pterodactyl.sso_secret'),
        'user_id' => 1,
    ]);

    if (!$response->successful() || !$response->json('success')) {
        return redirect()->back()->withError(
            $response->json('message', 'Something went wrong, please contact an administrator.')
        );
    }

    return redirect()->away($response->json('redirect'));
}
```

The redirect URL points to `/sso/{token}` on the panel. Opening it logs the user in and invalidates the token. A token is valid for 60 seconds and can only be used once.

Logging in to administrator accounts or accounts with two-factor authentication enabled is refused.

## Support

Questions or problems: https://builtbyotte.com/help

## License

MIT. See [LICENSE](LICENSE). Adapted from the original WemX SSO package by WemX-Pro, which was abandoned.
