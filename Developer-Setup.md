Install Mercurial using brew or whatever.

hg clone http://www.cognitivefoundry.org/mercurial/Foundry/

cd Foundry/

edit pom.xml and remove:

		<plugin>
			<groupId>org.apache.maven.plugins</groupId>
			<artifactId>maven-gpg-plugin</artifactId>
			<version>1.4</version>
			<executions>
				<execution>
					<id>sign-artifacts</id>
					<phase>verify</phase>
					<goals>
						<goal>sign</goal>
					</goals>
				</execution>
			</executions>
		</plugin>

Edit Components/LearningCore/pom.xml and add this dependency:

		<dependency>
			<groupId>${project.groupId}</groupId>
			<artifactId>gov-sandia-cognition-common-data</artifactId>
			<version>${project.version}</version>
			<scope>compile</scope>
		</dependency>

mvn clean install -DskipTests