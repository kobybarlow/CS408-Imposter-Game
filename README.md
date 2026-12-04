# Imposter Game

Imposter Game is a pass-and-play party game built with Ruby on Rails and SQLite. Players share one device. Everyone sees the same secret word except one randomly selected player, the imposter. Players take turns giving clues, then vote on who they think the imposter is.

## How to Play

1. Choose a category and enter the names of 2–10 players.
2. Pass the device around so each player can privately reveal their role. The imposter sees their role without seeing the secret word.
3. Take turns giving clues about the word. The imposter tries to blend in.
4. When the group is ready, select **Start voting** and submit the group's choice.
5. The results page reveals the imposter, the secret word, and whether the group caught the imposter.

The game includes three sample categories with five words each. Use the **Categories** page to add or edit categories and words.

## Run the App

### Ubuntu

From the repository root, run:

```bash
./start.sh
```

The script checks system dependencies, sets up Ruby 4.0.4 and Bundler as needed, installs the gems, prepares the SQLite database, loads sample data, and starts the Rails server.

Open the URL printed by the script. The default is [http://127.0.0.1:3000](http://127.0.0.1:3000). If port 3000 is already in use, run `PORT=3001 ./start.sh`.

### Windows

With Ruby 4.0.4 and Bundler installed, run these commands from the repository root:

```powershell
bundle install
bundle exec rails db:prepare db:seed
bundle exec rails server
```

Open [http://localhost:3000](http://localhost:3000).

## Run Tests

From the repository root, run:

```bash
bundle exec rails db:migrate RAILS_ENV=test
bundle exec rails test
```

The test suite covers game setup, role reveal, clue turns, voting, and results.

## Deploy to AWS EC2

### First-time server setup

Copy `deploy/setup-ec2.sh` and `deploy/imposter-game.service` to the same directory on the Ubuntu EC2 instance. On the instance, run:

```bash
sudo bash setup-ec2.sh
```

The setup script installs system dependencies and Ruby, configures nginx, and enables the Rails systemd service so it can start at boot. Before the first deployment, configure `/etc/imposter-game.env` on the instance with the production environment variables, including `SECRET_KEY_BASE`. Keep this file and your SSH key out of Git.

### Deploy a release

From a clean, committed checkout on Ubuntu with the app dependencies installed, run:

```bash
./deploy/deploy.sh -h PUBLIC_IP -i /path/to/ec2-key.pem
```

Replace `PUBLIC_IP` with the instance's public IP address and use the path to your EC2 SSH key. The script runs the Rails tests, uploads the committed application, prepares the production database, precompiles assets, restarts the Rails service, and checks the `/up` endpoint.

For Checkpoint 7, run the deployment from a checkout of the `cp7` tag so the live app matches the submitted commit.

### Verify automatic startup

After rebooting the EC2 instance, reconnect and run:

```bash
systemctl is-enabled nginx imposter-game.service
systemctl is-active nginx imposter-game.service
```

Both services should report `enabled` and `active`. Open the live site and the health endpoint to confirm the app responds after reboot.

## Live Site

- [Play Imposter Game](http://52.34.222.19/)
- [Health check](http://52.34.222.19/up)