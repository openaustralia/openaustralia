# Capistrano 3.x Capfile
require 'capistrano/setup'
require 'capistrano/deploy'
require 'capistrano/scm/git'
install_plugin Capistrano::SCM::Git
require 'capistrano/bundler'
require 'capistrano/composer'
# Check for this ruby manager first in openaustralia-parser:bin/run
require 'capistrano/rbenv'
require 'capistrano/tagging3'
require 'capistrano/aws'
require 'net/ssh/proxy/command'

# Load custom tasks
Dir.glob('lib/capistrano/tasks/*.rake').each { |r| import r }

# Override git:create_release to use a cached working copy with submodules
# instead of git archive which doesn't include submodule content
namespace :git do
  task :create_release do
    on roles(:all) do
      cached_copy = "#{shared_path}/cached-copy"

      if test("[ -d #{cached_copy}/.git ]")
        within cached_copy do
          execute :git, 'fetch', '--prune', 'origin', fetch(:branch)
          execute :git, 'reset', '--hard', "origin/#{fetch(:branch)}"
          execute :git, 'clean', '-d', '-x', '-f'
          execute :git, 'submodule', 'init'
          # Prune stale remote-tracking refs first: deleted-then-reused branch
          # names upstream (e.g. `test` replaced by `test/scripts`) otherwise
          # make the submodule fetch below fail with a ref lock error.
          execute :git, 'submodule', 'foreach', '--recursive', 'git remote prune origin'
          execute :git, 'submodule', 'update', '--recursive'
        end
      else
        execute :git, 'clone', '--branch', fetch(:branch), fetch(:repo_url), cached_copy
        within cached_copy do
          execute :git, 'submodule', 'init'
          execute :git, 'submodule', 'update', '--recursive'
        end
      end

      # Copy contents (not the directory itself) to release path
      execute :mkdir, '-p', release_path
      execute :cp, '-a', "#{cached_copy}/.", "#{release_path}/"

      # twfy/REVISION: this submodule's own HEAD, for Sentry release tracking
      # (twfy's init.php reads it) - not the umbrella repo's own commit, which
      # Capistrano's default deploy:set_current_revision would capture instead
      # (via git:set_current_revision, itself no-op here: repo_path is never
      # populated by this custom task). It's twfy's code that actually runs,
      # so it's twfy's commit that needs to identify a deploy in Sentry.
      twfy_revision = capture(:git, '-C', "#{cached_copy}/twfy", 'rev-parse', 'HEAD').strip
      execute :bash, '-c', "\"echo #{twfy_revision} > #{release_path}/twfy/REVISION\""
    end
  end
end

namespace :deploy do
  desc 'Create symlinks to shared directories'
  task :symlink_shared do
    on roles(:all) do
      links = {
        'searchdb' => "#{shared_path}/shared/search/searchdb",
        'openaustralia-parser/configuration.yml' => "#{shared_path}/parser_configuration.yml",
        'twfy/conf/general' => "#{shared_path}/general",
        'twfy/scripts/alerts-lastsent' => "#{shared_path}/alerts-lastsent",
        'twfy/www/docs/sitemap.xml' => "#{shared_path}/sitemap.xml",
        'twfy/www/docs/sitemaps' => "#{shared_path}/sitemaps",
        'twfy/www/docs/images/mps' => "#{shared_path}/images/mps",
        'twfy/www/docs/images/mpsL' => "#{shared_path}/images/mpsL",
        'twfy/www/docs/images/mpsXL' => "#{shared_path}/images/mpsXL",
        'twfy/www/docs/rss/mp' => "#{shared_path}/rss/mp",
        'twfy/www/docs/debates/debates.rss' => "#{shared_path}/rss/senate.rss",
        'twfy/www/docs/senate/senate.rss' => "#{shared_path}/rss/senate.rss"
      }

      within release_path do
        # Copy checked-in images to shared area
        execute :bash, '-c', "'cp twfy/www/docs/images/mps/* #{shared_path}/images/mps 2>/dev/null || true'"
        execute :bash, '-c', "'cp twfy/www/docs/images/mpsL/* #{shared_path}/images/mpsL 2>/dev/null || true'"

        # Remove directories with checked-in files before symlinking
        execute :bash, '-c', "'rm -rf twfy/www/docs/images/mps twfy/www/docs/images/mpsL twfy/www/docs/rss/mp'"

        # Create symlinks
        links.each do |from, to|
          execute :ln, '-sf', to, from
        end
      end
    end
  end

  desc 'Compile run-with-lockfile'
  task :compile_lockfile do
    on roles(:all) do
      within release_path do
        execute :gcc, '-o', 'twfy/scripts/run-with-lockfile', 'twfy/scripts/run-with-lockfile.c'
      end
    end
  end

  desc 'Restart Apache'
  task :restart do
    on roles(:web) do
      execute :sudo, '/usr/sbin/apache2ctl', 'restart'
    end
  end

  task :setup_db do
    on roles(:db) do
      within current_path do
        execute :bash, '-c', "mysql < #{current_path}/twfy/db/schema.sql"
      end
    end
  end

  desc 'Run pending Phinx database migrations'
  task :migrate do
    on primary(:app) do
      within release_path.join('twfy') do
        execute 'vendor/bin/phinx', 'migrate', '-c', 'phinx.php'
      end
    end
  end

  desc 'Install npm dependencies and build twfy/www/docs/style/tailwind/tailwind.css'
  task :npm_build_css do
    on roles(:app) do
      within release_path.join('twfy') do
        execute :npm, 'ci'
        execute :npm, 'run', 'build:css'
      end
    end
  end
end

after 'git:create_release', 'deploy:symlink_shared'
after 'deploy:symlink_shared', 'deploy:compile_lockfile'
# capistrano-composer hooks `before 'deploy:updated', 'composer:install'`, which
# runs after our git:create_release/symlink_shared/compile_lockfile chain (part of
# deploy:updating) but before deploy:updated. Hook migrate and the npm/Tailwind
# build off composer:install directly so they run at the same point in the chain.
after 'composer:install', 'deploy:migrate'
after 'composer:install', 'deploy:npm_build_css'
after 'deploy:published', 'deploy:restart'

namespace :parse do
  desc 'Parse member data and load into OpenAustralia'
  task :members do
    on roles(:app) do
      within current_path do
        # No bash -c here, SSHKit already executes commands directly.
        execute 'openaustralia-parser/bin/run', 'parse-members.rb'
      end
    end
  end

  desc "Publish every state's members files as XML, without loading a database"
  task :state_members do
    on roles(:app) do
      within current_path do
        execute 'openaustralia-parser/bin/run', 'parse-state-members.rb'
      end
    end
  end

  # The states hansard:load-state-members accepts, each with its members files in the parser's data/<state>.
  %w[act nsw nt sa tas vic wa].each do |state|
    desc "Load the #{state.upcase} members files into OpenAustralia"
    task :"#{state}_members" do
      on roles(:app) do
        # The command reads data/<state> in the parser, which sits beside twfy in the release.
        within "#{current_path}/twfy" do
          execute :php, 'artisan', 'hansard:load-state-members', state, "../openaustralia-parser/data/#{state}"
        end
      end
    end
  end
end
