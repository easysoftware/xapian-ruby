# encoding: utf-8
# Install the xapian binaries into the lib folder of the gem
require 'rbconfig'

c = RbConfig::CONFIG

def system!(cmd)
  puts cmd
  system(cmd) or raise
end

source_dir = 'xapian_source'
version = "1.4.33"
core = "xapian-core-#{version}"
bindings = "xapian-bindings-#{version}"
xapian_config = "#{Dir.pwd}/#{core}/xapian-config"

task :default do
  # The archives are the original Xapian releases, our changes are only in the patches.
  [core, bindings].each { |x| system! "tar -xJf #{source_dir}/#{x}.tar.xz" }
  system! "patch -p1 -d #{core} < #{source_dir}/xapian-core-stemmers.patch"
  system! "patch -p1 -d #{core} < #{source_dir}/xapian-core-zero-cutoff.patch"
  system! "patch -p1 -d #{core} < #{source_dir}/xapian-core-partial-stopwords.patch"
  system! "patch -p1 -d #{core} < #{source_dir}/xapian-core-snippet-ngrams.patch"
  system! "patch -p1 -d #{bindings} < #{source_dir}/xapian-bindings-64bit.patch"

  prefix = Dir.pwd
  ENV['LDFLAGS'] = "-L#{prefix}/lib"
  ENV['CXXFLAGS'] = "-fms-extensions"

  system! "mkdir -p lib"

  Dir.chdir core do
    system! "./configure --prefix=#{prefix} --exec-prefix=#{prefix} --enable-64bit-docid --enable-64bit-termcount --enable-64bit-termpos --disable-documentation"
    system! "make"
    system! "cp -r .libs/* ../lib/"
  end

  Dir.chdir bindings do
    ENV['RUBY'] ||= "#{c['bindir']}/#{c['RUBY_INSTALL_NAME']}"
    ENV['XAPIAN_CONFIG'] = xapian_config
    system! "./configure --prefix=#{prefix} --exec-prefix=#{prefix} --with-ruby --disable-documentation"
    system! "make"
  end

  system! "cp -r #{bindings}/ruby/.libs/_xapian.* lib"
  system! "cp #{bindings}/ruby/xapian.rb lib"

  system! "rm lib/*.a"
  system! "rm lib/*.la"
  system! "rm lib/*.lai"

  system! "rm -R #{bindings}"
  system! "rm -R #{core}"
  system! "rm -R #{source_dir}"
end
