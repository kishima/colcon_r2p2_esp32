# Rakefile
require 'fileutils'

SRC_DIR = 'src'
REPOS_FILE = 'repos.yaml'

desc 'Import repositories and build with colcon'
task :default => [:prepare, :import, :build]

desc 'Create src directory if missing'
task :prepare do
  unless Dir.exist?(SRC_DIR)
    puts "==> Creating #{SRC_DIR}/"
    FileUtils.mkdir_p(SRC_DIR)
  end
end

desc 'Import repositories via vcs'
task :import do
  unless File.exist?(REPOS_FILE)
    abort "Error: #{REPOS_FILE} not found"
  end
  puts "==> Importing repositories from #{REPOS_FILE}"
  sh "vcs import #{SRC_DIR} < #{REPOS_FILE}"
end

desc 'Build all packages via colcon'
task :build do
  puts "==> Building workspace with colcon"
  sh "colcon build --merge-install"
end
